# Circuit Breaker Proof Slice — PromptPilot


## Risk addressed


PromptPilot drafts support replies by calling an external model provider. When the provider is slow or failing, every incoming request still attempts the upstream call, causing doomed calls to pile up, exhausting resources, and spreading the failure across the service.


## Chosen control


A **circuit breaker** (`src/circuitBreaker.js`) wrapping the model provider call in `src/replyService.js`:


- Starts in `CLOSED` state, counting `calls` and `failures`.
- Trips to `OPEN` when `failures / calls >= failureThreshold` and `calls >= minimumRequests`.
- While `OPEN` and within `openMillis`, short-circuits immediately by throwing `CircuitOpenError` without calling the provider, allowing `replyService` to return the safe fallback (`"Your ticket is queued for a human agent."`).
- After `openMillis` elapses (using the injected `now()` clock), transitions to `HALF_OPEN` and allows a probe call: a successful probe resets counts and transitions to `CLOSED`; a failed probe re-opens the circuit.


## How to run / test


Prerequisite: Node.js 18 or newer.


```bash
node --test
```


## Evidence


Running `node --test` executes all 8 tests across `test/circuitBreaker.test.js` and `test/replyService.test.js`:


```text
✔ stays closed below the minimum request volume
✔ opens once failures cross the threshold with enough volume
✔ short-circuits without calling the dependency while open
✔ probes after the open window and closes on a successful probe
✔ a failed probe re-opens the circuit
✔ reports state changes for observability
✔ returns a model draft while the provider is healthy
✔ degrades to a safe fallback once the circuit opens
ℹ tests 8
ℹ pass 8
ℹ fail 0
```


## Observability note


- **Metrics**:
 - `metrics.breaker_open_total` increments on every transition to `OPEN`.
 - `metrics.short_circuited_total` increments on every call rejected while `OPEN`.
 - `metrics.success_total` and `metrics.failure_total` track upstream call outcomes.
- **State changes**: `options.onStateChange(state)` is invoked on every state transition (`OPEN`, `HALF_OPEN`, `CLOSED`).


## Trade-off


Failing fast with a fallback (`"Your ticket is queued for a human agent."`) trades automated draft generation during an outage for system stability and predictable latency. Additionally, using a simple cumulative counter rather than a sliding time window means a low-volume steady trickle of failures could eventually trip the breaker if not reset.


## Remaining risk


- **Slow/hanging calls**: This breaker counts rejected/thrown errors; without an accompanying request timeout, a hung provider call can still tie up a worker before failing.
- **Concurrent `HALF_OPEN` probes**: Under high concurrency right as `openMillis` expires, multiple in-flight requests could enter `HALF_OPEN` before the first probe resolves.
- **Single-instance state**: Breaker state is in-memory per process, so each instance trips and recovers independently.


## How this production control protects my Modules 1–3 design


In Modules 1–3, the PromptPilot support workflow relies on an external LLM provider on the critical path of ticket handling. Adding this circuit breaker isolates the core ticketing and fallback path from upstream model provider outages, ensuring that degraded external dependencies result in graceful degradation (queuing for a human agent) rather than cascading timeouts or service unavailability.