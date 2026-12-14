# PRA-PERF-01A/B — Praebere reservation and EMD performance audit

Baseline: Praebere 0.1.19 from PON-LC-01D.3A. The audited control, service and Ollama adapter source files were checked against the release archive. This is a source and controlled-runtime audit. No service upgrade is required.

## Findings

| Path | Observed behaviour |
| --- | --- |
| Warm reservation, single primary Ollama, through EMD handover | Zero Ollama HTTP requests in the controlled probe. Reservation and EMD use the cached primary catalogue. The EMD still reads operator model attributes, which is a MongoDB read with the production attribute store. |
| Warm reservation, primary Ollama with another Ollama provider configured | Three `GET /api/tags` and three `GET /api/ps` requests to the secondary provider, even though the primary was selected. The three catalogue reads occur in reservation, EMD construction, and EMD attribute resolution. |
| Activation or last-owner unload paused at the provider | An unrelated reservation for a different model and a model-discovery request both waited. Warm runtime-state and primary-only catalogue reads returned while the provider call was paused. |
| Live EMD construction of about five seconds in prior runs | Cause remains unmeasured. The audited Ollama adapter uses tags metadata and has no `/api/show` request in this path. Distinguish an attribute-store delay, secondary-provider HTTP delay, and cold catalogue initialization using live stage timings. |

The probe used the real Ollama adapter with a simulated HTTP transport and the real Praebere service and reservation handler. The contention check paused provider operations using events. These results establish call counts and blocking behaviour, without estimating wall-clock savings on the live host.

## Lock and I/O boundaries

| Scope | Work covered |
| --- | --- |
| Session reservation lock in `control.py` and `service.py` | The same session serializes reservation, EMD construction and handover, activation, and release. Failed handover can roll back the reservation while it still holds this lock. |
| Global state lock during reservation | Validates reconciliation state and termination fences, enforces the immutable target, mutates reservation state, and persists the change. Catalogue lookup occurs before the lock. |
| Global state lock during activation | Includes provider status, model load and runtime-state persistence. For a cold Ollama load, service status, adapter preflight and adapter verification can together make three `/api/tags`/ `/api/ps` pairs around one `/api/generate` load request. |
| Global state lock during release | Removes the session, checks remaining reserved or active users, unloads an owned model when eligible, and persists the release and termination fence. Ollama unload checks residency before and after its `/api/generate` request. |
| Other global state lock acquisitions | Startup reconciliation pending state, discovery's read of session allocation, periodic cleanup candidate capture, full reconciliation's state updates and provider activation loop, reset's eligibility and state mutation, controlled shutdown's final state update, and restore's store read. The full reconciliation obtains the Pontis snapshot outside this lock. |

The global lock spans providers as well as models, so a reservation for another provider also reaches the same lock. The controlled contention probe exercised a different model on the same provider. Runtime persistence is a shared snapshot write, and the code guards against cancellation allowing an older write to overwrite a newer snapshot. Changes to lock scope need to preserve that ordering and shared-model unload protection.

## Proposed implementation order

1. Add separate timing for catalogue acquisition in EMD, effective model attribute reads, global lock wait, and runtime-state persistence. Compare the same standalone and concurrent replay runs using request and session IDs.
2. Reuse the selected provider's discovered model within one reservation and EMD operation. Avoid querying unrelated providers along this path. Preserve explicit full catalogue refresh for discovery and preserve the operator attribute-store read. Keep cached metadata, live residency and immutable session targets distinct.
3. Design the activation and release lock change separately. Keep same-session serialization, serialize physical operations on the same provider and model, and recheck ownership and termination before committing state. Validate shared-model use, cancellation, failed persistence, reconciliation and termination during activation before changing the global lock boundary.
