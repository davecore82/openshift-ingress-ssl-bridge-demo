# OpenShift Sharded Ingress + SSL Bridge Blind Spot — "Before" Reproducer

This repo documents a reproducer for a common production pattern: an OpenShift
cluster with a **sharded Ingress Controller** dedicated to a group of
applications, fronted by a load balancer operating in **SSL Bridge / TLS
passthrough mode**. It demonstrates, with real traffic and real logs, why a
load balancer in that mode is structurally unable to inspect or block
anything based on the HTTP request path — regardless of vendor or how good
the policy engine is — because it never decrypts the traffic in the first
place.

The motivating case: a Spring Boot application exposing sensitive
[Actuator](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)
endpoints (`/actuator/env`, `/actuator/heapdump`, etc.) behind exactly this
kind of setup. No path-based control at the load balancer can stop it while
it's in SSL Bridge mode, no matter what rule you try to write.

## Architecture

```
curl (client)
   |
   | HTTPS, SNI = app hostname
   v
+-----------------------------+
| TCP-mode passthrough proxy  |   <-- stands in for a load balancer/appliance
| (HAProxy, mode tcp)         |       running in "SSL Bridge" mode
| Never decrypts anything.    |
| Logs show TCP connections   |
| only - no HTTP method, host,|
| or path is ever visible.    |
+-----------------------------+
   |
   | raw encrypted bytes, forwarded untouched
   v
+-----------------------------+
| OpenShift sharded Ingress   |   <-- "ingress2": a second IngressController,
| Controller ("ingress2")     |       its own AWS Load Balancer, serving only
| edge-terminated Route       |       Routes labeled `type: sharded`
+-----------------------------+
   |
   | plain HTTP, after the router decrypts
   v
+-----------------------------+
| Vulnerable Spring Boot app  |
| management.endpoints.web.   |
| exposure.include: "*"       |
+-----------------------------+
```

## What's in this repo

- `ingress2-ingresscontroller.yaml` — the sharded `IngressController` used to
  isolate the app traffic on its own AWS Load Balancer, selecting only Routes
  labeled `type: sharded`.
- `haproxy-ssl-bridge.cfg` — the HAProxy config used as a stand-in for a
  commercial load balancer/appliance in SSL Bridge mode. The important part
  is `mode tcp` on both the frontend and backend — this is pure Layer 4
  forwarding, with zero HTTP awareness.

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

3. **Stand up the SSL Bridge stand-in** on a small EC2 instance (or any host
   with network access to the Ingress Controller's Load Balancer):
   ```
   dnf install -y haproxy
   # edit haproxy-ssl-bridge.cfg, replacing <ingress2-elb-hostname>
   # with the real hostname from step 1
   cp haproxy-ssl-bridge.cfg /etc/haproxy/haproxy.cfg
   systemctl enable --now haproxy
   ```

4. **Send traffic through the passthrough box**, resolving the app's
   hostname to the HAProxy instance's IP instead of the real Ingress
   Controller:
   ```
   curl -k --resolve <app-hostname>:443:<haproxy-public-ip> \
     https://<app-hostname>/actuator/env
   ```

## Result

Every sensitive endpoint is fully reachable through the passthrough box,
identical to hitting the Ingress Controller directly:

| Endpoint | Result through SSL Bridge passthrough |
|---|---|
| `/actuator/health` | `200` |
| `/actuator/env` | `200` — full environment, including secrets |
| `/actuator/configprops` | `200` |
| `/actuator/heapdump` | `200` |
| `/actuator/logfile` | `200` |
| `/actuator/loggers` | `200` |

And critically, the passthrough proxy's own logs prove *why* no path-based
rule could ever be applied here, not just that one wasn't:

```
haproxy[...]: Connect from <client-ip>:<port> to <local-ip>:443 (ssl_bridge_in/TCP)
```

That's the entirety of what the proxy ever sees — a TCP connection, nothing
more. No HTTP method, no Host header, no path. It isn't that blocking wasn't
configured; it's that the information needed to block it was never available
at that layer to begin with.

## Takeaway

If a load balancer/appliance in front of an OpenShift Ingress Controller is
running in SSL Bridge / TLS passthrough mode, **no amount of policy
configuration on that device can block specific URL paths**, because it
never terminates TLS and therefore never sees the HTTP request at all. Fixing
this requires one of:

1. Fixing the application config directly (the real fix — restrict
   `management.endpoints.web.exposure.include` to only what's needed).
2. Moving TLS termination to the load balancer (SSL Offload, typically with
   re-encryption to the backend) so it can actually evaluate a path-based
   policy — a real architectural change, not a config toggle, and one that
   needs to account for anything relying on mutual TLS, which depends on the
   original client handshake reaching the backend untouched.
3. A per-application mitigation inside OpenShift itself (e.g., an additional
   `Route` scoped to the sensitive path, pointing at a dead-end `Service`),
   independent of whatever the load balancer in front of it can or can't do.
