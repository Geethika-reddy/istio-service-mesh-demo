# Istio Service Mesh Demo

A hands-on service mesh build on a local Kubernetes cluster (minikube, Apple
Silicon), covering traffic management, mutual TLS, and resilience patterns
using Istio 1.30.3 and the Bookinfo sample application.

## Stack

- **Cluster:** minikube (Docker driver), Kubernetes
- **Mesh:** Istio 1.30.3, sidecar injection mode
- **Sample app:** Bookinfo (productpage → reviews → ratings, plus details)
- **Observability:** Kiali, Prometheus

## What this demonstrates

### 1. Mesh installation & sidecar injection
Installed Istio's control plane (`istiod`, ingress/egress gateways) and
enabled automatic sidecar injection on the `default` namespace. Verified via
`kubectl get pods` that every Bookinfo pod came up `2/2` (app container +
`istio-proxy` sidecar).

### 2. Ingress traffic
Exposed the app externally through an Istio `Gateway` + `VirtualService`,
tunneled locally via `minikube tunnel`, and confirmed the Bookinfo
`productpage` loading end-to-end through the mesh.

### 3. Traffic splitting (canary release)
Configured a `DestinationRule` defining `reviews` v1/v2/v3 as subsets, then a
weighted `VirtualService` splitting traffic 90/10 between v1 (no ratings) and
v3 (star ratings). Verified in-browser across repeated refreshes — roughly
1-in-10 loads showing the v3 star-rating variant, confirming the weighted
split was actually being enforced by the mesh rather than just configured.

### 4. Mutual TLS (STRICT mode)
Applied a mesh-wide `PeerAuthentication` policy setting `mtls.mode: STRICT`.
Verified enforcement with a real negative test rather than just checking
config: deployed a pod *without* a sidecar
(`sidecar.istio.io/inject=false`) and attempted a plaintext call to
`productpage`. The call failed with **curl exit code 56** (connection reset)
— proof that Istio was rejecting non-mTLS connections rather than the policy
being silently ignored.

### 5. Fault injection & resilience
Injected a 50%-probability, 5-second fixed delay on calls to `ratings`, and
added an outlier-detection circuit breaker (`consecutive5xxErrors: 3`) on
`reviews`.

**Finding worth calling out:** Bookinfo's `reviews` service has a hardcoded
3-second timeout when calling `ratings`. Injecting a 5-second delay exceeded
that timeout roughly half the time, surfacing as "Ratings service is
currently unavailable" on the product page — a live demonstration of how a
downstream latency spike cascades into a caller-side failure when timeouts
aren't tuned to match. This is exactly the kind of gap circuit breakers and
proper timeout budgets are meant to catch, and it showed up in this demo
without being deliberately staged.

### 6. Observability
Deployed Kiali + Prometheus via Istio's sample addons. The traffic graph
confirmed, visually and in real time:
- Live request flow across `productpage → reviews → ratings`/`details`
- Circuit-breaker badges on `reviews` and `ratings`, reflecting the
  `DestinationRule` from step 5
- Request-level success/error rates (97.69% success / 2.31% error — the
  error share matching the fault-injection timeout behavior above)

## Verification summary

| Capability | How it was verified |
|---|---|
| Sidecar injection | `kubectl get pods` — all pods `2/2` Ready |
| Ingress routing | Bookinfo loaded via ingress gateway + `minikube tunnel` |
| Canary traffic split | Repeated browser refreshes showing ~90/10 v1/v3 split |
| Strict mTLS | No-sidecar test pod → `curl` exit code 56 (connection reset) |
| Fault injection | Product page alternating between normal load and "Ratings service is currently unavailable" |
| Circuit breaker config | Kiali graph showing circuit-breaker badge on `reviews`/`ratings` |
| Observability | Kiali traffic graph with live rates and error percentages |

## What I'd do differently in production
- Tune `reviews`'s call timeout to `ratings` alongside any injected-latency
  testing, rather than leaving the mismatch to surface as user-facing errors
- Apply mTLS and traffic policies per-namespace/per-team rather than
  mesh-wide, to roll out incrementally
- Wire circuit-breaker trips and mTLS policy violations into an actual
  alerting pipeline (see the SigNoz alerting project) rather than relying on
  manually checking Kiali

## Cleanup
```bash
kubectl delete pod test-no-sidecar
minikube delete
```

## Screenshots
_(Add: Bookinfo product page · v1 vs v3 canary split · mTLS rejection
terminal output · fault-injection before/after · Kiali traffic graph)_
