# Resilience Strategy

## Controls
- Retry budget capped at 20%
- Exponential backoff with jitter
- Circuit breakers using App Mesh/Envoy
- Idempotency keys for transactions
- Load shedding for non-critical services
- Capacity maintained below 75%
