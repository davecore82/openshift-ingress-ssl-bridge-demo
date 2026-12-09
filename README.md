# OpenShift Sharded Ingress + SSL Bridge vs. SSL Offload — Before/After Reproducer

This repo documents a reproducer for a common production pattern: an OpenShift
cluster with a **sharded Ingress Controller** dedicated to a group of
applications, fronted by a load balancer. It proves, with real traffic and
real logs, two things:

1. **Before**: a load balancer running in **SSL Bridge / TLS passthrough
   mode** is structurally unable to inspect or block anything based on the
   HTTP request path — regardless of vendor or how good its policy engine
   is — because it never decrypts the traffic in the first place.
2. **After**: once that same load balancer is reconfigured to actually
   terminate TLS (SSL Offload, re-encrypting to the backend), a simple
   path-based rule works exactly as expected, with no changes needed on the
   OpenShift side.

The motivating case: a Spring Boot application exposing sensitive
[Actuator](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)
endpoints (`/actuator/env`, `/actuator/heapdump`, etc.) behind exactly this
kind of setup.

## Architecture

**Before — SSL Bridge (TCP passthrough):**

```
curl (client)
   |  HTTPS, SNI = app hostname
   v
+-----------------------------+
| TCP-mode passthrough proxy  |   <-- stands in for a load balancer/appliance
| (HAProxy, mode tcp)         |       running in "SSL Bridge" mode
| Never decrypts anything.    |
| Logs show TCP connections   |
| only - no HTTP method, host,|
| or path is ever visible.    |
+-----------------------------+
   |  raw encrypted bytes, forwarded untouched
   v
+-----------------------------+
| OpenShift sharded Ingress   |   <-- "ingress2": a second IngressController,
| Controller ("ingress2")     |       its own AWS Load Balancer, serving only
| edge-terminated Route       |       Routes labeled `type: sharded`
+-----------------------------+
   |  plain HTTP, after the router decrypts
   v
+-----------------------------+
| Vulnerable Spring Boot app  |
| management.endpoints.web.   |
| exposure.include: "*"       |
+-----------------------------+
```

**After — SSL Offload (TLS termination + path ACL):**

```
curl (client)
   |  HTTPS
   v
+-----------------------------+
| HTTP-mode terminating proxy |   <-- same box, now actually decrypting
| (HAProxy, mode http)        |       and evaluating a path ACL
| Blocks /actuator/* except   |
| /actuator/health with a 403,|
| re-encrypts everything else |
| to the backend.             |
+-----------------------------+
   |  re-encrypted HTTPS, allowed requests only
   v
+-----------------------------+
| OpenShift sharded Ingress   |   <-- unchanged - no OpenShift-side
| Controller ("ingress2")     |       config change was needed
| edge-terminated Route       |
+-----------------------------+
   |
   v
+-----------------------------+
| Vulnerable Spring Boot app  |   <-- still misconfigured; protected
| (unchanged)                 |       entirely by the proxy now
+-----------------------------+
```

## What's in this repo

- `ingress2-ingresscontroller.yaml` — the sharded `IngressController` used to
  isolate the app traffic on its own AWS Load Balancer, selecting only Routes
  labeled `type: sharded`. **Identical in both the before and after states —
  no OpenShift-side change was required to fix this.**

  **Important:** creating a sharded `IngressController` is not exclusive by
  default. The *default* `IngressController` will continue to admit and
  serve the same Routes unless you explicitly exclude them, which means the
  app stays reachable through the default router's own Load Balancer/VIP
  completely bypassing whatever is protecting the shard. To make the shard
  truly exclusive:
  ```
  oc patch ingresscontroller default -n openshift-ingress-operator --type=merge \
    -p '{"spec":{"routeSelector":{"matchExpressions":[{"key":"type","operator":"NotIn","values":["sharded"]}]}}}'
  ```
  This is worth checking in any real environment that relies on a sharded
  ingress for security isolation (e.g., "all traffic for these apps goes
  through this one controlled path") — if the default router hasn't been
  explicitly excluded, there may be a second, unprotected path to the same
  applications via its separate Load Balancer address.
- `haproxy-ssl-bridge.cfg` — the "before" config: pure Layer 4 TCP
  passthrough, standing in for a load balancer/appliance in SSL Bridge mode.
- `haproxy-ssl-offload-after.cfg` — the "after" config: real TLS termination
  (`mode http`), a path-based ACL blocking everything under `/actuator/`
  except `/actuator/health`, and re-encryption to the backend.

The vulnerable Spring Boot application itself isn't included here — it's the
same minimal reproducer app (Spring Boot 3.2, `management.endpoints.web.
exposure.include: "*"`) used in other write-ups; any app with that config
will reproduce this.

## Reproduction steps

1. **Create the sharded Ingress Controller:**
   ```
   oc apply -f ingress2-ingresscontroller.yaml
   ```
   Wait for it to provision its own Load Balancer:
   ```
   oc get svc router-ingress2 -n openshift-ingress -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
   ```

2. **Deploy the vulnerable app and label its Route for this shard:**
   ```
   oc label route <app-route-name> -n <namespace> type=sharded
   ```
   Use an `edge`-terminated Route (the common real-world case).

3. **Before: stand up the SSL Bridge stand-in** on a small EC2 instance (or
   any host with network access to the Ingress Controller's Load Balancer):
   ```
   dnf install -y haproxy
   # edit haproxy-ssl-bridge.cfg, replacing <ingress2-elb-hostname>
   # with the real hostname from step 1
   cp haproxy-ssl-bridge.cfg /etc/haproxy/haproxy.cfg
   systemctl enable --now haproxy
   ```
   Send traffic through it, resolving the app's hostname to the HAProxy
   instance's IP instead of the real Ingress Controller:
   ```
   curl -k --resolve <app-hostname>:443:<haproxy-public-ip> \
     https://<app-hostname>/actuator/env
   ```

4. **After: switch to SSL Offload** on the same box:
   ```
   openssl req -x509 -newkey rsa:2048 -nodes -days 30 \
     -keyout /tmp/tls.key -out /tmp/tls.crt \
     -subj "/CN=haproxy-demo" -addext "subjectAltName=DNS:<app-hostname>"
   mkdir -p /etc/haproxy/certs
   cat /tmp/tls.crt /tmp/tls.key > /etc/haproxy/certs/combined.pem
   # edit haproxy-ssl-offload-after.cfg, replacing <ingress2-elb-hostname>
   # and <app-hostname> with the real values
   cp haproxy-ssl-offload-after.cfg /etc/haproxy/haproxy.cfg
   systemctl restart haproxy
   ```
   Re-run the same curl commands against `/actuator/env`, `/actuator/health`,
   and a normal application endpoint.

## Results

| Endpoint | Before (SSL Bridge) | After (SSL Offload + ACL) |
|---|---|---|
| `/actuator/health` | `200` | `200` — unchanged, still real data |
| `/actuator/env` | `200` — full environment, including secrets | `403` |
| `/actuator/configprops` | `200` | `403` |
| `/actuator/heapdump` | `200` | `403` |
| `/actuator/logfile` | `200` | `403` |
| `/actuator/loggers` | `200` | `403` |
| `/actuator/info` | `200` | `403` |
| Normal app traffic (`/`, `/api/...`) | works | works, unaffected |

### Before: the proxy's own logs prove it never saw the request

```
haproxy[...]: Connect from <client-ip>:<port> to <local-ip>:443 (ssl_bridge_in/TCP)
```

That's the entirety of what the proxy ever sees in SSL Bridge mode — a TCP
connection, nothing more. No HTTP method, no Host header, no path. It isn't
that blocking wasn't configured; the information needed to block it was
never available at that layer to begin with.

### After: the same box, now with full visibility and enforcement

```
... ssl_offload_in~ ssl_offload_in/<NOSRV> ... 403 ... "GET https://<app-hostname>/actuator/heapdump HTTP/2.0"
... ssl_offload_in~ ingress2_terminated/ingress2 ... 200 ... "GET https://<app-hostname>/actuator/health HTTP/2.0"
... ssl_offload_in~ ingress2_terminated/ingress2 ... 200 ... "GET https://<app-hostname>/api/quote HTTP/2.0"
```

Blocked requests are denied before ever reaching the backend (`<NOSRV>`);
allowed requests are forwarded and re-encrypted to `ingress2` as normal.
**No change was made on the OpenShift side between the before and after
states** — `ingress2-ingresscontroller.yaml` and the vulnerable app are
identical in both scenarios. The only thing that changed is how the proxy in
front of it handles TLS.

## Takeaway

If a load balancer/appliance in front of an OpenShift Ingress Controller is
running in SSL Bridge / TLS passthrough mode, **no amount of policy
configuration on that device can block specific URL paths**, because it
never terminates TLS and therefore never sees the HTTP request at all.
Moving it to SSL Offload (with re-encryption to the backend) resolves this
completely and requires no OpenShift-side changes — but it is a real
architectural change, not a config toggle, and needs to account for:

- **Certificate management** moving to the load balancer (it now needs the
  actual TLS certificate/key, which it never needed in Bridge mode).
- **Mutual TLS**, if any application relies on it — passthrough is the only
  OpenShift Route termination type that preserves the original client
  handshake end-to-end, so anything depending on that needs a separate plan.

Other mitigations that don't depend on the load balancer at all:

1. Fixing the application config directly (the real fix — restrict
   `management.endpoints.web.exposure.include` to only what's needed).
2. A per-application mitigation inside OpenShift itself (e.g., an additional
   `Route` scoped to the sensitive path, pointing at a dead-end `Service`),
   independent of whatever the load balancer in front of it can or can't do.
