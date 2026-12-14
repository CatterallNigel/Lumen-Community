# **Lumen — Development Handover**

**Date:** 10 December 2026\
**Scope:** Lifecycle reliability, Praebere performance, Continuation Control, Rogare UI and outstanding associated development.

This handover is intended to allow development to continue in a new conversation without having to repeat the architectural discussions, implementation decisions or integration findings.

It distinguishes completed and validated work from outstanding requirements, deferred development and proposed implementation details.

## **1. Development principles**

The following principles should be maintained throughout subsequent development.

- Deliver complete, versioned source packages as ZIP files, not patches.
- Use the latest validated source package as the implementation baseline.
- Implement changes in manageable, independently testable increments.
- Avoid unrelated architectural changes or unnecessary refactoring.
- Preserve existing validated functionality.
- Run Ruff, Mypy and the complete relevant Pytest suite.
- Clearly identify any validation that could not be performed.
- Do not describe an increment as implemented until the source changes have actually been made and a complete package is available.
- Maintain the established separation of responsibilities between Lumen services.

The immediate development priority is to complete the lifecycle reliability work before returning to the Continuation Controller.

## **2. Overall development roadmap**

| Reference         | Description                                        | Status                            |
| ----------------- | -------------------------------------------------- | --------------------------------- |
| MOD-SEP-01        | SEP persistence and availability                   | Completed                         |
| MOD-SEP-01A       | SEP presentation and associated improvements       | Completed                         |
| MOD-CC-01A        | Continuation Policy authoring                      | Completed                         |
| MOD-CC-01A.1      | Continuation Policy UI alignment                   | Completed                         |
| MOD-CC-01B        | Continuation Policy resolution into SEP            | Implemented                       |
| ROG-01A           | Existing continuation mechanism audit              | Completed                         |
| PON-LC-01A        | Lifecycle source investigation                     | Completed                         |
| PON-LC-01B.1      | Nuntius diagnostic history                         | Validated                         |
| PON-LC-01B.2      | Praebere lifecycle diagnostics                     | Validated                         |
| PON-LC-01B.3      | Timeout classification and alignment               | Validated                         |
| PON-LC-01C        | Reservation reconciliation                         | Normal-path validated             |
| PON-LC-01D.1      | Termination source audit                           | Initial audit completed           |
| **PON-LC-01D.2A** | **Pontis termination independence**                | **Immediate next implementation** |
| PON-LC-01D.2B     | Termination notification retry                     | Pending                           |
| PON-LC-01D.3A     | Praebere reconciliation alignment                  | Pending                           |
| PON-LC-01D.3B     | Moderari restart reconciliation                    | Pending                           |
| PON-LC-01D.3C     | Vestigare restart reconciliation                   | Pending                           |
| PON-LC-01D.4      | Termination integration validation                 | Pending                           |
| PON-LC-01E        | Lifecycle UI and messages                          | Pending                           |
| PON-LC-01F        | Combined lifecycle failure testing                 | Pending                           |
| PRA-PERF-01       | Reservation and EMD performance                    | High priority                     |
| PRA-TD-01         | Praebere test typing corrections                   | Deferred to next Praebere update  |
| MOD-CC-01C        | Moderari Continuation Controller                   | Deferred                          |
| Rogare UI         | Continuation and lifecycle presentation            | Pending                           |
| Servire UI        | Operations overview and authorisation improvements | Pending                           |

The outstanding Continuation Control and UI work must not be lost as a consequence of the lifecycle reliability investigation.

## **3. Current source baselines**

The following packages represent the latest known development baselines.

| Service   | Version                                | Latest relevant development             |
| --------- | -------------------------------------- | --------------------------------------- |
| Pontis    | 0.8.11                                 | PON-LC-01C                              |
| Praebere  | 0.1.18                                 | PON-LC-01C                              |
| Nuntius   | 0.4.7                                  | PON-LC-01B.3                            |
| Moderari  | 3.2.14.33                              | MOD-CC-01B                              |
| Repetere  | 0.20.32                                | MOD-CC-01B                              |
| Rogare    | 0.5.9.1                                | Conversation export                     |
| Vestigare | Latest Recording Button Styles package | Recording and termination functionality |
| Fiducia   | Latest installed package               | Replay scheduling                       |

The principal source packages required for the immediate work are:

```
Lumen-Pontis-PON-LC-01C-0.8.11-Full.zip
Lumen-Praebere-PON-LC-01C-0.1.18-Full.zip
Lumen-Nuntius-PON-LC-01B.3-0.4.7-Full.zip
Lumen-Moderari-MOD-CC-01B-3.2.14.33-Full.zip
Lumen-Repetere-MOD-CC-01B-0.20.32-Full.zip
Lumen-Rogare-Conversation-Export-Full.zip
Lumen-Vestigare-Recording-Button-Styles-Full.zip
```

Confirm the actual package versions against the installed development environment before making changes. In particular, obtain the current Servire and Fiducia packages when their respective development resumes.

## **4. Architectural invariants**

### **4.1 Component responsibilities**

| Component   | Responsibility                                                                |
| ----------- | ----------------------------------------------------------------------------- |
| Servire     | Operational management, configuration, service status and authorisation       |
| Pontis      | Authoritative session lifecycle, client routing and tool bridge               |
| Praebere    | Provider abstraction, model reservation, activation and release               |
| Moderari    | Execution orchestration, SIE, CIM, adapters, filters and continuation control |
| Vestigare   | Recording and historical interaction evidence                                 |
| Repetere    | Experiment preparation, replay execution and comparison                       |
| Fiducia     | Scheduled replay execution                                                    |
| Nuntius     | Inter-service control messaging                                               |
| Rogare      | Interactive client console                                                    |
| Aestimare   | Assessment and behavioural evaluation                                         |
| Instrumenta | Future dedicated tool discovery, adaptation and execution service             |

### **4.2 Session lifecycle**

The agreed lifecycle is:

1. Pontis creates the authoritative session.
2. Praebere reserves the selected provider and model.
3. Praebere constructs the EMD for discovery.
4. Moderari resolves available Filter and Execution Profiles.
5. The client selects its Execution Profile.
6. At First Ask, Moderari resolves the execution configuration and materialises the SEP.
7. Vestigare acknowledges the SEP.
8. Execution proceeds once the required preparation succeeds.
9. Praebere activates the model when required for execution.
10. Pontis authoritatively terminates the session.
11. Receiving services perform their respective cleanup.

The following invariants must be preserved:

- One session has one provider and model.
- Reservation is distinct from physical model loading.
- Provider and model selection become immutable for the session.
- The SEP is immutable once accepted.
- SEP acknowledgement is required irrespective of whether conversation recording is enabled.
- Physical model unloading must not affect another session that still requires the model.
- A terminated session must never be resurrected by a late acknowledgement.
- A communication failure must not automatically be interpreted as an operational failure.

### **4.3 Execution Profile and SEP distinction**

The Execution Profile represents the user's selected execution configuration.

The SEP represents the resolved execution configuration actually used for the session.

The SEP contains the resolved adapters, filters, system prompt, execution mode, tools, provider/model and applicable CIM version. It must contain the resolved Continuation Policy where applicable.

The SEP must not depend on the continued existence of the original named Execution Profile or Filter Profile.

This is particularly important for Repetere experiments and historical replay.

# **Part I — Lifecycle reliability**

## **5. Background to the lifecycle investigation**

During concurrent Rogare and Repetere execution, Rogare intermittently reported:

```
Model selection failed:
Nuntius control request failed.
```

Investigation established that Praebere could successfully complete model reservation after Pontis had already timed out.

The original failure was therefore not necessarily a failed reservation. It was a failure to receive confirmation within the configured deadline.

This led to the PON-LC-01 development sequence.

## **6. Completed lifecycle increments**

### **6.1 PON-LC-01B.1 — Nuntius diagnostic history**

Nuntius diagnostic history was increased from 100 to a configurable default of 1,000 entries.

The previous limit allowed routine status polling to displace relevant failure evidence before diagnostic export.

Operational configuration:

```
diagnostics:
  history_limit: 1000
```

The installed configuration must be checked because updating the source package does not necessarily replace an existing operational configuration file.

**Status:** Implemented and validated.

### **6.2 PON-LC-01B.2 — Praebere lifecycle diagnostics**

Detailed timing diagnostics were introduced for:

- Reservation runtime state.
- Provider catalogue retrieval.
- Reservation completion.
- EMD construction.
- EMD handover.
- Provider status.
- Physical model loading.
- Physical model unloading.
- Total activation and release duration.

These diagnostics have proved valuable in isolating the shared synchronisation dependency.

**Status:** Implemented and validated.

### **6.3 PON-LC-01B.3 — Timeout classification and alignment**

Pontis was updated to classify Praebere lifecycle operations consistently with Nuntius.

The extended lifecycle timeout applies to model selection, execution-profile discovery, execution activation and execution release.

Recommended operational configuration:

**Nuntius**

```
control:
  timeout_seconds: 30.0
  model_lifecycle_timeout_seconds: 300.0

diagnostics:
  history_limit: 1000
```

**Pontis**

```
nuntius:
  host: 127.0.0.1
  port: 11440
  path: /control/obt
  timeout_seconds: 40.0
  model_lifecycle_timeout_seconds: 330.0
```

**Repetere**

```
nuntius:
  url: http://127.0.0.1:11440
  control_timeout_ms: 40000
  model_lifecycle_timeout_ms: 360000

pontis:
  url: http://127.0.0.1:11435
  session_timeout_ms: 450000
```

**Rogare**

```
nuntius:
  timeout_seconds: 40.0
```

These are the recommended values from the previous implementation. Preserve the remainder of each existing configuration.

The timeout changes successfully accommodated the observed concurrent reservation delays.

**Outstanding consideration:** Composite operations containing multiple sequential lifecycle requests may still have outer deadlines that do not accommodate the worst-case cumulative duration. This requires review during final lifecycle integration testing.

**Status:** Implemented and validated within the tested conditions.

### **6.4 PON-LC-01C — Reservation reconciliation**

Implemented in Pontis 0.8.11 and Praebere 0.1.18.

The purpose is to distinguish an unsuccessful reservation from an unconfirmed reservation outcome.

The implemented contract retains the original model selection outcome in Praebere, associated with the session and original request identity.

Pontis can retrieve the original outcome using:

```
\obt praebere model selection-outcome <request_id>
```

The retained outcome includes the original structured selection response, including EMD and applicable profile information.

The reconciliation operation must not repeat:

- Model reservation.
- Provider discovery.
- EMD construction.
- EMD handover.

If the original outcome remains unknown, Pontis retains the unresolved selection state.

The user may retry the same selection to retrieve confirmation or terminate the session. A conflicting model selection must not be accepted while the original outcome remains unresolved.

Execution must not proceed on the assumption that an unconfirmed selection succeeded.

Termination remains available.

**Validation completed:**

- Standalone Rogare session.
- Model reservation.
- Execution Profile selection.
- First Ask and model activation.
- Normal termination.
- Repetere replay.
- Concurrent Rogare session during Repetere preparation.
- Independent session execution and termination.

The latest integration test retained 877 Nuntius requests, with 436 belonging to the latest test interval. All completed successfully, and no requests remained in flight.

**Outstanding validation:** Controlled loss of the original reservation acknowledgement. Normal-path integration did not exercise the `selection-outcome` recovery path.

This must be included in PON-LC-01F.

## **7. PON-LC-01D — Termination reconciliation**

### **7.1 Agreed architecture**

Pontis is the authoritative owner of session termination.

The terminating client or service requests termination from Pontis. Pontis informs Praebere, Moderari and Vestigare.

**No downstream service can veto authoritative session termination by failing to acknowledge cleanup.**

The agreed approach is:

- Pontis retains and retries unacknowledged termination notifications during normal runtime.
- Receiving services reconcile their own outstanding resources against Pontis following restarts.
- Receiving-service reconciliation must distinguish Pontis being unavailable from Pontis confirming that a session no longer exists.

Session termination and downstream resource cleanup are separate concerns.

### **7.2 Existing termination commands**

Retain the existing commands:

```
\obt praebere execution release
\obt moderari session terminated
\obt vestigare session terminated
```

No replacement Nuntius protocol is required.

### **7.3 Notification outcome contract**

| Outcome                           | Required interpretation                      |
| --------------------------------- | -------------------------------------------- |
| Successful acknowledgement        | Cleanup confirmed                            |
| Confirmed resource already absent | Cleanup confirmed                            |
| Timeout                           | Cleanup unconfirmed                          |
| Service unavailable               | Cleanup unconfirmed                          |
| Explicit failure                  | Cleanup unresolved; retain diagnostic reason |

An arbitrary HTTP 404 must not automatically be interpreted as successful cleanup. Its meaning must be established from the receiving service's contract.

In all cases, the Pontis session remains terminated once authoritative closure completes.

## **8. PON-LC-01D.1 — Source audit findings**

The previous source audit identified the following implementation points. These should be reopened and verified against the actual baseline before editing.

### **8.1 Pontis**

Principal files:

```
src/lumen_pontis/http/proxy.py
src/lumen_pontis/sessions/lifecycle.py
```

Relevant methods:

```
_close_authoritative_session_locked()complete_close()confirm_reconciled_releases()
```

The existing termination implementation reportedly returns prematurely when Praebere release or Moderari termination is unsuccessful.

Consequently, a failed Praebere release can prevent notification of Moderari and Vestigare.

The lifecycle registry currently couples closure to Praebere release through logic equivalent to:

```
state = "closed" if released else "release_pending"
```

This is incompatible with the agreed termination contract.

Pontis already exposes a release reconciliation endpoint:

```
POST /_pontis/lifecycle/reconciliation/releases
```

Reuse and extend this endpoint rather than introducing a duplicate mechanism.

### **8.2 Praebere**

Principal files:

```
src/lumen_praebere/service.py
src/lumen_praebere/reconciliation.py
src/lumen_praebere/control.py
```

Existing functionality identified:

- Session-specific reservation and release synchronisation.
- Termination fencing.
- Reservation and execution target removal.
- Runtime state persistence.
- Repeated release handling.
- Best-effort physical unloading.
- Authoritative Pontis session snapshot reconciliation.
- Orphaned reservation handling.

Praebere already contains substantial reconciliation functionality. It should be aligned with the revised Pontis contract rather than replaced.

### **8.3 Moderari**

Existing command:

```
\obt moderari session terminated
```

The previous audit identified functionality for Pontis origin validation, EMD release, execution termination and closure persistence.

Repeated termination of an already-terminal session is supported.

An HTTP 503 can indicate unsuccessful closure persistence even if in-memory termination has occurred.

Outstanding verification:

- Preservation of the original closure timestamp.
- Preservation of historical SEP and execution evidence.
- Reconciliation of persisted incomplete sessions following restart.

### **8.4 Vestigare**

Existing command:

```
\obt vestigare session terminated
```

The previous audit identified:

- Pontis origin validation.
- Session-specific termination guards.
- Active recording closure.
- Successful acknowledgement when no active recording exists.
- `close_all()` during graceful shutdown.

Outstanding verification concerns unexpected termination and restart, particularly recordings persisted as active when their Pontis sessions no longer exist.

## **9. PON-LC-01D.2A — Pontis termination independence**

**This is the immediate next implementation.**

**Baseline:** Pontis 0.8.11.

**Intended deliverable:** Pontis 0.8.12 complete source package, subject to confirming version availability.

### **9.1 Required changes**

Modify the authoritative session termination implementation so that:

1. Pontis prevents further execution when termination begins.
2. Praebere release is attempted using the existing command and bounded timeout.
3. Failure to receive Praebere confirmation does not stop termination.
4. Moderari is notified regardless of the Praebere outcome.
5. Vestigare is notified regardless of the Praebere or Moderari outcome.
6. Pontis completes authoritative session closure.
7. Outstanding downstream acknowledgements remain distinguishable from confirmed cleanup.
8. Subsequent reconciliation updates cleanup status without reopening the session.

The existing ACP cancellation, prompt draining and finalisation safeguards must be preserved.

### **9.2 Session state**

The session must be capable of representing:

```
session_state: closed
execution_active: false

termination_acknowledgements:
  praebere: unconfirmed
  moderari: acknowledged
  vestigare: acknowledged
```

This is an illustrative representation, not an agreed final storage schema.

Reuse existing `release_state` and other lifecycle fields wherever appropriate.

Do not introduce a parallel session lifecycle registry.

### **9.3 Release reconciliation**

Adapt the existing reconciliation confirmation mechanism to accept successful release confirmation for an already-closed session.

A subsequent successful release confirmation must:

- Update release acknowledgement status.
- Preserve the original closure timestamp.
- Preserve the terminal session state.
- Avoid repeating unrelated termination notifications.

### **9.4 Scope exclusions**

Do not implement during D.2A:

- Automatic retry worker.
- Praebere lock redesign.
- New receiving-service restart mechanisms.
- New lifecycle UI.
- Continuation Controller.
- Unrelated refactoring.

These belong to later increments.

### **9.5 Required regression tests**

| Scenario                           | Expected result                                 |
| ---------------------------------- | ----------------------------------------------- |
| All services acknowledge           | Normal closure                                  |
| Praebere timeout                   | Moderari and Vestigare notified; session closed |
| Praebere explicit failure          | Session closed; release unresolved              |
| Moderari timeout                   | Vestigare notified; session closed              |
| Vestigare failure                  | Session closed; recording cleanup unconfirmed   |
| All receiving services unavailable | Authoritative closure still completes           |
| Late reservation acknowledgement   | Session remains closed                          |
| Repeated termination               | Idempotent behaviour                            |
| Reconciled release after closure   | Release state updated only                      |
| Concurrent unrelated session       | Unaffected                                      |
| Active ACP prompt                  | Existing safeguards preserved                   |

### **9.6 Current implementation status**

Despite several attempts in the previous conversation, no completed D.2A source modification or validated ZIP was produced.

Restart this increment from the validated Pontis 0.8.11 package.

Do not assume that an extracted temporary working directory contains completed changes.

## **10. PON-LC-01D.2B — Runtime notification retry**

Once D.2A is complete, implement the runtime retry mechanism.

The agreed design is a Pontis-managed asynchronous mechanism retaining outstanding termination notifications independently of session state.

The proposed initial design is:

| Property                   | Proposed implementation                    |
| -------------------------- | ------------------------------------------ |
| Notification identity      | Session ID and destination service         |
| Retry interval             | Configurable; suggested default 30 seconds |
| Transport                  | Existing Nuntius client                    |
| Commands                   | Existing termination commands              |
| Duplicate retries          | Prevent concurrent duplicate attempts      |
| Successful acknowledgement | Clear outstanding notification             |
| Failure                    | Retain notification and diagnostic reason  |
| Shutdown                   | Stop worker cleanly                        |

The retry interval is a proposed implementation default, not an agreed fixed value.

Avoid uncontrolled retries and excessive diagnostic logging.

The retry worker must not block unrelated session execution or cause one slow destination to indefinitely starve other outstanding notifications.

The current preference is to avoid a new database collection solely for runtime retries. However, the implications of losing in-memory notifications on Pontis restart must be addressed through receiving-service reconciliation.

In particular, consider the case where Pontis restarts but the receiving services do not. Startup-only reconciliation in the receiving services would not necessarily recover this case.

## **11. PON-LC-01D.3 — Receiving-service reconciliation**

### **11.1 D.3A — Praebere**

Extend the existing Praebere reconciliation mechanism where necessary.

Requirements:

- Accept closed Pontis sessions with outstanding release acknowledgements.
- Release stranded reservations.
- Preserve termination fences.
- Unload models only when no remaining session requires them.
- Confirm reconciled releases through the existing Pontis endpoint.
- Distinguish unavailable Pontis from an authoritative missing-session response.
- Preserve existing reservation reconciliation functionality.

Include PRA-TD-01 in this source update.

### **11.2 D.3B — Moderari**

Verify and implement reconciliation of persisted session execution state following restart.

Requirements:

- Reconcile against authoritative Pontis state.
- Close stranded execution state.
- Preserve SEP and historical execution evidence.
- Preserve original closure timestamps where already established.
- Support repeated termination notifications.
- Recover unsuccessful closure persistence.
- Do not terminate sessions merely because Pontis is temporarily unavailable.

### **11.3 D.3C — Vestigare**

Verify and implement reconciliation of stranded recordings following unexpected restart.

Requirements:

- Identify recordings still marked active.
- Check the authoritative Pontis session state.
- Close recordings whose sessions have terminated or are authoritatively absent.
- Preserve all recorded messages and associated evidence.
- Treat repeated termination notifications as successful when no recording remains active.
- Do not close valid recordings solely because Pontis cannot be contacted.

## **12. PON-LC-01D.4 — Termination integration validation**

Normal-path validation alone is insufficient.

Required integration scenarios include:

- Standalone Rogare session termination.
- Repetere experiment termination.
- Concurrent Rogare and Repetere termination.
- Praebere unavailable during termination.
- Moderari unavailable during termination.
- Vestigare unavailable during termination.
- Receiving service becomes available after termination.
- Duplicate termination notifications.
- Pontis restart.
- Receiving-service restart.
- Stranded reservation recovery.
- Stranded recording recovery.
- Model shared by multiple active sessions.
- Termination while ACP execution is still draining.

Verify persisted state and operational logs, rather than relying solely on the UI.

## **13. PON-LC-01E — Lifecycle UI and messages**

The purpose is to ensure that the UI accurately communicates lifecycle outcomes.

The original issue was a misleading model selection failure message when the actual reservation outcome was merely unconfirmed.

### **Rogare**

Distinguish:

| Situation                   | Suggested user-facing meaning             |
| --------------------------- | ----------------------------------------- |
| Model selection in progress | Awaiting reservation confirmation         |
| Reservation rejected        | Model selection rejected                  |
| Reservation outcome unknown | Reservation outcome unconfirmed           |
| Reconciliation succeeds     | Model selection confirmed                 |
| Session terminated          | Session ended                             |
| Cleanup remains outstanding | Session ended; downstream cleanup pending |

A successfully reconciled selection must not leave the user with an apparently unresolved fatal error.

The historical occurrence of a timeout may remain available as diagnostic evidence, but the current operational status must reflect the reconciled outcome.

### **Repetere**

Distinguish:

- Replay preparation failure.
- SEP rejection.
- SEP acknowledgement timeout.
- Session termination.
- Replay execution failure.
- Downstream cleanup outstanding.
- Genuine Recovery Required state.

A completed replay must not be marked as requiring recovery merely because a downstream termination acknowledgement was delayed.

A Pontis authoritative session-not-found response should continue to trigger the normal termination path.

### **Servire**

Expose sufficient lifecycle information to distinguish active sessions from terminated sessions with outstanding cleanup.

The precise UI layout remains to be agreed as part of the Operations Overview redesign.

## **14. PON-LC-01F — Combined lifecycle failure injection**

This is the final validation increment for the lifecycle reliability work.

It must include the outstanding PON-LC-01C reservation acknowledgement failure tests as well as the termination reconciliation tests.

Test cases must establish the distinction between:

- Request never delivered.
- Request delivered but response lost.
- Explicit rejection.
- Successful operation with delayed acknowledgement.
- Service restart during an operation.
- Late acknowledgement following authoritative termination.

Validate that no scenario results in:

- Duplicate reservations.
- Unintended EMD regeneration.
- Duplicate model activation.
- Session resurrection.
- Stranded recordings.
- Unintended unloading of models used by other sessions.
- False Recovery Required states.
- Unbounded waiting.

# **Part II — Praebere performance**

## **15. PRA-PERF-01 — Reservation and EMD Construction Performance Review**

This is a separate, high-priority workstream.

The timeout changes addressed reliability but did not resolve the underlying performance problem.

### **15.1 Observed concurrent reservation timings**

| Test         | Standalone BotPsy reservation | Concurrent BotPsy reservation |
| ------------ | ----------------------------- | ----------------------------- |
| PON-LC-01B.2 | 7.880s                        | 17.572s                       |
| PON-LC-01B.3 | 8.149s                        | 14.964s                       |
| PON-LC-01C   | 8.146s                        | 19.805s                       |

The latest PON-LC-01C test produced the following breakdown:

| Stage                                  | Standalone | Concurrent |
| -------------------------------------- | ---------- | ---------- |
| Provider catalogue                     | 2.521s     | 2.531s     |
| Reservation stage, including catalogue | 2.535s     | 13.255s    |
| EMD construction                       | 4.992s     | 5.630s     |
| EMD handover                           | 0.618s     | 0.919s     |
| Total                                  | 8.146s     | 19.805s    |

The reservation stage accounted for approximately 92% of the additional concurrent selection duration.

Across three integration tests, the waiting reservation completed approximately 17ms, 37ms and 35ms after the concurrent model load completed.

This is compelling evidence of a shared synchronisation dependency.

### **15.2 PRA-PERF-01A — Confirmed source finding**

The previous source audit identified:

```
self._state_lock = asyncio.Lock()
```

In:

```
src/lumen_praebere/service.py
```

The reported implementation holds this service-wide lock while awaiting provider status, physical model loading and runtime persistence.

The reservation implementation requires the same lock.

The physical unloading path also reportedly holds the shared lock during provider I/O.

The relevant structure is equivalent to:

```
async with self._state_lock:    ...    status = await candidate.status(target.model)    ...    await candidate.load(target.model)    ...    await self._persist_runtime_state()
```

Consequently, a logical reservation for one session can wait for physical model loading associated with another session.

The lock is service-wide rather than provider-specific or model-specific.

**The user explicitly agreed that this finding should be recorded under PRA-PERF-01A without changing the lock during the termination reconciliation work.**

The precise source locations should be reverified against the current Praebere package.

### **15.3 Remaining synchronisation investigation**

Establish:

- Exact acquisition and release scope of `_state_lock`.
- All operations that acquire it.
- Provider HTTP requests executed while holding it.
- Persistence operations executed while holding it.
- Interaction with session-specific reservation locks.
- Whether read-only catalogue access is unnecessarily blocked.
- Whether model unloading causes equivalent contention.
- Whether different providers unnecessarily block one another.

Add lock-wait and lock-hold timing instrumentation if necessary to distinguish synchronisation delay from persistence and provider execution duration.

### **15.4 PRA-PERF-01B — Provider catalogue and metadata audit**

Even without concurrent execution, EMD construction consistently takes approximately five seconds.

Investigate:

- Whether provider catalogue information is retrieved repeatedly.
- Whether model metadata is retrieved on every reservation.
- Whether EMD construction makes repeated requests to Ollama.
- Whether the same metadata is requested during both selection and EMD construction.
- Whether provider metadata retrieval slows when the provider is executing inference.
- Which information is static, dynamic or session-specific.

The user noted that repeated Ollama metadata requests during inference could reasonably explain some of the observed delay.

This remains a hypothesis to verify.

### **15.5 PRA-PERF-01C — Optimisation design**

Evaluate safe options after the audit:

- Narrower shared-state lock scope.
- Session-specific synchronisation.
- Provider/model-specific lifecycle synchronisation.
- Safe metadata reuse.
- Avoidance of unnecessary provider calls.
- Read-only state snapshots where appropriate.

Do not simply remove the global lock.

Any redesign must preserve:

- Reservation consistency.
- Same-session serialisation.
- Provider/model immutability.
- Activation consistency.
- Termination fencing.
- Runtime state persistence.
- Protection against unloading models used by another session.

### **15.6 PRA-PERF-01D/E — Implementation and validation**

Implement only agreed optimisations.

Compare before-and-after performance using:

- Standalone Rogare.
- Concurrent Rogare and Repetere.
- Two sessions using the same model.
- Two sessions using different models.
- Different providers where available.
- Concurrent model activation and release.
- Read-only catalogue retrieval during physical model loading.

The objective is to remove unnecessary synchronisation and repeated metadata retrieval, not merely increase timeouts further.

## **16. PRA-TD-01 — Praebere Mypy corrections**

Two outstanding Mypy errors were reported against Praebere 0.1.18:

```
tests\test_reservation_outcome.py:16:
error: Cannot assign to a method [method-assign]

tests\test_reservation_outcome.py:29:
error: Item "None" of "ControlResponse | None"
has no attribute "model_dump" [union-attr]

Found 2 errors in 1 file
(checked 42 source files)
```

Both are in the new reservation outcome regression test.

Proposed corrections:

- Replace direct method assignment with a suitable monkeypatch or mock.
- Establish that the response is not `None` before calling `model_dump()`.

These corrections are deliberately deferred until the next Praebere source update.

No standalone package is required solely for these two corrections.

Acceptance requires Ruff, Mypy and the complete Pytest suite to pass.

# **Part III — Continuation Policy and Continuation Control**

## **17. Background**

Lumen currently has continuation limits implemented independently in client and bridge components.

These are hard-coded implementation restrictions rather than resolved execution policies.

The agreed architectural change is to make Moderari the sole continuation-control authority.

Continuation Control must become a reusable, configurable part of Lumen's execution configuration, recorded in the immutable SEP and applied consistently to interactive and replay execution.

## **18. ROG-01A — Existing continuation mechanism audit**

The previous source audit identified the following hard-coded limits.

### **Rogare**

```
src/lumen_rogare/tool_continuation.py
```

Existing constant:

```
MAX_TOOL_CYCLES = 16
```

The `complete_ask()` implementation uses a bounded loop and raises a `ToolContinuationError` when the limit is exceeded, resulting in HTTP 502.

### **Pontis**

```
src/lumen_pontis/http/proxy.py
```

Existing constant:

```
_MAX_TOOL_CYCLES = 8
```

Applied within:

```
_forward_chat_with_tool_bridge()
```

### **Repetere**

No equivalent fixed continuation-cycle cap was identified during the previous audit.

### **Moderari**

Moderari currently processes individual model interactions and has structured backchannel events, but the outstanding Continuation Controller must provide the authoritative per-Ask enforcement mechanism.

### **Agreed decision**

**Remove the independent Rogare and Pontis continuation limits once Moderari provides authoritative enforcement.**

Preserve their existing request construction, tool routing and transport responsibilities.

Do not remove the existing limits before the Moderari enforcement path is implemented and validated.

## **19. Agreed Continuation Policy architecture**

### **19.1 First-class Filter**

Continuation Policy is a first-class reusable Filter.

It belongs alongside other Filter types in Moderari.

The policy must not become a separate independent configuration system.

The selection hierarchy is:

```
Continuation Policy
        |
        v
Filter Profile
        |
        v
Execution Profile
        |
        v
Resolved immutable SEP
        |
        v
Moderari Continuation Controller
```

A Filter Profile may contain a maximum of one Continuation Policy.

An Execution Profile selects its Filter Profile.

There must not be an additional independent Continuation Policy selector in the Execution Profile UI.

### **19.2 Default policy**

A default Continuation Policy is managed within Moderari.

Where an adapter-enabled execution configuration does not explicitly resolve a Continuation Policy, the applicable default policy is used.

The default must be resolved and copied into the SEP.

Subsequent changes to the default must not alter an already-accepted SEP.

### **19.3 Explicit None policy**

A built-in, immutable `None` Continuation Policy is available.

Selecting this policy explicitly disables continuation-limit enforcement.

It must not be confused with simply omitting a policy.

| Configuration                    | Effective behaviour                   |
| -------------------------------- | ------------------------------------- |
| Explicit Continuation Policy     | Enforce resolved policy               |
| No explicit policy               | Resolve applicable default            |
| Explicit `None` policy           | No continuation-limit enforcement     |
| Adapters disabled / pass-through | Implicit `None` enforcement behaviour |

The built-in `None` Filter Profile is not necessarily equivalent to selecting the explicit `None` Continuation Policy. Adapter-enabled execution using the built-in Filter Profile still resolves the applicable default where required.

### **19.4 Snapshot semantics**

Continuation Policies must follow the established snapshot approach used for resolved configuration such as System Prompts.

Once selected and materialised, the resolved policy must not change because its original authoring object is edited or deleted.

The SEP must contain sufficient policy information for execution and historical replay without relying on a mutable external policy definition.

## **20. Completed Continuation Policy increments**

### **20.1 MOD-CC-01A — Policy authoring**

Implemented reusable Continuation Policy authoring in Moderari.

This introduced the policy configuration and management functionality.

### **20.2 MOD-CC-01A.1 — UI alignment**

Implemented the agreed UI corrections:

- Standard Moderari navigation.
- Built-in immutable `None` policy.
- Continuation Policy available through Filter Profile's Add Filter functionality.
- Maximum one policy per Filter Profile.
- Snapshot behaviour.
- Removal of the independent Execution Profile UI selector.

Legacy API compatibility fields were retained where necessary.

This increment concerned authoring and selection, not runtime enforcement.

### **20.3 MOD-CC-01B — SEP resolution**

Implemented Continuation Policy resolution into the immutable SEP.

The latest Moderari and Repetere packages incorporate this functionality.

Required semantics:

- Preserve an explicit resolved policy.
- Resolve the applicable default for an older adapter-enabled SEP that does not contain a policy.
- Resolve before SEP hashing, registration and acknowledgement.
- Preserve explicit `None`.
- Preserve pass-through semantics.
- Preserve fixed SEP reuse in Repetere.

For a historical SEP lacking a policy, the first accepted preparation resolves the applicable default. Subsequent fixed-SEP runs reuse that resolved configuration rather than repeatedly selecting the current default.

### **20.4 Validation**

The previous concurrent validation demonstrated that:

- A fixed Repetere policy with values `16 / 32` remained unchanged.
- A new Rogare session resolved the updated default values `10 / 42`.
- The two sessions retained independent execution configuration.
- All 11 acceptance criteria were reported as passed.

This establishes policy resolution and session isolation.

It does **not** establish runtime continuation enforcement, which remains outstanding.

The precise field names and complete policy schema must be taken from the current Moderari implementation rather than inferred from these example values.

## **21. MOD-CC-01C — Moderari Continuation Controller**

**Status: Outstanding and deferred until lifecycle reliability work is complete.**

This is the principal remaining Continuation Control implementation.

### **21.1 Authoritative controller**

Moderari must be the sole authority for deciding whether execution may continue within an Ask.

Rogare, Pontis and Repetere must not independently impose conflicting continuation policies.

The controller evaluates the policy resolved in the session's SEP.

It must not retrieve the current default or mutable policy definition during execution.

### **21.2 Ask-level scope**

Continuation accounting applies to the current Ask.

A single Ask may involve multiple model interactions and tool calls before producing its final Answer.

A subsequent user Ask begins a new continuation-accounting scope.

Do not introduce a new Ask identifier unnecessarily. Reuse the existing execution identity and boundaries.

### **21.3 Conceptual execution flow**

**New Ask**

Initialise per-Ask continuation accounting

Model interaction

**Moderari Continuation Controller**

Evaluate resolved SEP policy and current execution evidence

Continue

Tool execution and next model interaction

**Complete**

Return final Answer

Policy limit

Controlled end of Ask with explicit reason

The precise enforcement point must be established from the actual interaction and tool-routing source paths.

In particular, the implementation must prevent a disallowed additional continuation without inadvertently preventing the return of a valid final Answer.

### **21.4 Continuation accounting**

Use the existing policy schema and established terminology.

The implementation must establish precisely how it accounts for:

- Model interactions.
- Continuation cycles.
- Tool calls.
- Multiple tool calls within one model response.
- Tool results.
- Buffered responses.
- Streaming responses.
- Completed Asks.
- Interrupted Asks.

Do not count streaming chunks as separate model interactions.

Do not count duplicate transport events or retries as additional logical continuation activity.

The exact counter boundaries and policy-limit behaviour should be verified against the original policy authoring requirements before implementation.

### **21.5 Explicit None behaviour**

An explicit `None` policy disables policy-limit enforcement.

It does not disable:

- Execution accounting.
- Tool activity metrics.
- Execution evidence.
- Diagnostic events.
- Transport timeouts.
- Session termination.
- Cancellation.
- Existing transport-level safety mechanisms.

This distinction is essential.

### **21.6 Policy-limit outcomes**

A policy limit being reached is an execution-control outcome, not inherently a transport failure.

Moderari must communicate a structured reason that allows the client or replay service to distinguish:

- Normal Answer completion.
- Continuation limit reached.
- Tool-call limit reached, where applicable.
- Provider failure.
- Transport failure.
- User cancellation.
- Session termination.

The exact response schema and final Answer handling remain to be agreed following source inspection.

Avoid simply replacing Rogare's hard-coded HTTP 502 with another generic HTTP 502.

### **21.7 Execution evidence**

Continuation activity should be represented in Moderari's execution evidence.

Required information includes the effective policy, applicable counters and the reason execution ended.

The resolved policy remains part of the SEP.

Runtime counters and decisions belong to execution evidence, not to a mutable SEP.

### **21.8 Replay behaviour**

Repetere must execute against the policy contained in its fixed SEP.

Changing the current default policy must not change the behaviour of an existing fixed experiment.

Original Setup and New Setup must continue using the common execution path.

The controller must not introduce replay-specific enforcement semantics that differ from interactive execution without an explicitly agreed requirement.

## **22. Recommended subdivision of MOD-CC-01C**

The following is a proposed implementation sequence, rather than a previously finalised subdivision.

| Increment    | Scope                                                       |
| ------------ | ----------------------------------------------------------- |
| MOD-CC-01C.1 | Audit policy schema, Ask boundaries and enforcement points  |
| MOD-CC-01C.2 | Moderari per-Ask accounting and policy evaluation           |
| MOD-CC-01C.3 | Structured continuation decisions and execution evidence    |
| MOD-CC-01C.4 | Pontis integration and removal of fixed eight-cycle limit   |
| MOD-CC-01C.5 | Rogare integration and removal of fixed sixteen-cycle limit |
| MOD-CC-01C.6 | Repetere integration and fixed-SEP validation               |
| MOD-CC-01C.7 | Concurrent, buffered, streaming and failure-path validation |

The existing fixed limits must remain until the corresponding authoritative Moderari enforcement path is available.

### **Acceptance scenarios**

| Scenario                     | Expected result                      |
| ---------------------------- | ------------------------------------ |
| Default policy               | Resolved and enforced                |
| Explicit policy              | Correct policy enforced              |
| Explicit None                | No policy-limit enforcement          |
| Pass-through                 | No policy-limit enforcement          |
| Policy edited during session | Existing SEP unaffected              |
| New Ask                      | Counters reset appropriately         |
| Multiple tool calls          | Correct accounting                   |
| Streaming                    | No duplicate counting                |
| Buffered execution           | Equivalent logical enforcement       |
| Concurrent sessions          | Independent policy and counters      |
| Repetere Run Again           | Fixed policy reused                  |
| Policy limit reached         | Structured execution outcome         |
| Transport failure            | Distinct from policy outcome         |
| Session terminated           | Controller state correctly finalised |

# **Part IV — Rogare UI**

## **23. Rogare development objectives**

Rogare is the interactive client, not the execution-policy authority.

Its UI must present the execution configuration and execution status without independently determining Moderari's continuation decisions.

The latest known Rogare package includes conversation export functionality.

The outstanding UI development includes continuation presentation, lifecycle messaging and clearer execution feedback.

## **24. Execution Profile presentation**

Rogare already presents the selected Execution Profile and read-only response mode.

Preserve this behaviour.

The selected configuration should make it possible to understand the effective Continuation Policy without introducing a separate policy selection control.

The policy is selected through the Filter Profile associated with the Execution Profile.

Before First Ask, the UI may present the selected configuration. Once the SEP is accepted, authoritative effective-policy information should come from the resolved execution configuration.

Do not imply that changing a default policy changes the current session.

## **25. Continuation activity presentation**

The outstanding Rogare UI should provide useful visibility of execution progress during a multi-interaction Ask.

The following is a suggested presentation, subject to agreement on the final layout.

**Execution status**

Executing

Illustrative Rogare presentation

Execution Profile

**Development**

Continuation Policy

**Standard**

Response mode

**Buffered**

Elapsed

# **24s**

Continuation cycles

# **3 / 10**

Tool calls

# **7 / 42**

Awaiting model response following tool execution

The example counters and layout are illustrative, not an agreed final UI specification.

The actual UI should use authoritative Moderari metrics and the actual Continuation Policy schema.

For explicit `None`, display that limits are disabled while retaining useful execution counters.

## **26. Lifecycle and continuation messages**

Rogare must distinguish current operational status from historical diagnostic events.

Examples of meaningful messages include:

| Situation                         | Suggested message                       |
| --------------------------------- | --------------------------------------- |
| Reservation awaiting confirmation | Awaiting model reservation confirmation |
| Reservation unconfirmed           | Model reservation outcome unconfirmed   |
| Reservation reconciled            | Model reservation confirmed             |
| Tool execution                    | Executing tools                         |
| Model continuation                | Awaiting model continuation             |
| Policy limit reached              | Continuation Policy limit reached       |
| Normal completion                 | Answer completed                        |
| User cancellation                 | Ask cancelled                           |
| Session ended                     | Session terminated                      |

Do not report a controlled policy outcome as a generic connection or model failure.

Preserve the ability to export the conversation and relevant evidence.

## **27. Rogare implementation boundaries**

Rogare must continue to:

- Construct client requests.
- Maintain interactive conversation state.
- Present model responses.
- Participate in existing tool routing.
- Display execution status.
- Support cancellation and session termination.

Rogare must not:

- Resolve mutable continuation policy definitions.
- Independently override the resolved SEP.
- Maintain a conflicting continuation limit.
- Infer successful reservation from an unconfirmed response.
- Prevent session termination because downstream cleanup is outstanding.

The fixed `MAX_TOOL_CYCLES = 16` limit is to be removed only when the Moderari integration is ready.

# **Part V — Other outstanding Lumen development**

## **28. Servire — Operations Overview**

The Operations Overview redesign remains outstanding.

The user was considering a more useful dashboard while concurrently running Rogare and Repetere sessions.

The objective is to provide an operational view of Lumen rather than simply repeat individual service status information.

Potential information includes:

- Lumen overall operational state.
- Service health.
- Active sessions.
- Running replays.
- Reserved and loaded models.
- Outstanding lifecycle notifications.
- Provider activity.
- Resource utilisation.
- Recent operational errors.

The final dashboard structure has not yet been agreed.

Avoid implementing an extensive dashboard redesign without reviewing the current Servire UI and agreeing the information hierarchy.

## **29. Servire — Validate button**

An explicitly requested UI correction:

**When Lumen is Started, the Validate button must be disabled.**

The reasoning is that a successfully started Lumen instance has already passed the required validation.

Review the operational state transitions to ensure that the button becomes available again in the appropriate stopped or configuration-management state.

## **30. Servire — Authorisation retry**

The current reported behaviour is:

1. Servire starts.
2. Servire requests authorisation through Licencia.
3. Licencia cannot contact the authorisation server.
4. Lumen remains locked.
5. The operator must stop and restart Servire to attempt authorisation again.

The user explicitly requested a **Retry Authorization** button on the right-hand side of the Authorization section header.

The button should allow a manual authorisation request without restarting Servire.

Additional requirements to establish during source inspection:

- Disable duplicate simultaneous authorisation requests.
- Display authorisation request progress.
- Update the current authorisation state after the request.
- Display meaningful failure information.
- Preserve existing licensing restrictions.

## **31. Servire/Licencia — Licence persistence and startup grace**

An outstanding architectural question raised by the user:

If Lumen has a valid licence with several hours remaining when Servire shuts down, is that licence persisted and available at the next startup?

The existing reported behaviour includes a grace period when licence renewal fails while Lumen is already running, but this does not appear to be applied at startup.

Required investigation:

- Whether valid authorisation information is persisted.
- Whether expiry and grace-period information survive restart.
- Whether startup can validate a previously issued authorisation without contacting the server.
- Whether startup and runtime renewal apply consistent grace-period rules.
- Whether a server communication failure is incorrectly treated as an explicit authorisation rejection.

No decision has been made to extend licence validity beyond the authorised period or to bypass licensing checks.

This requires source and licensing-contract inspection before implementation.

## **32. Moderari — Context management**

Context management remains an important outstanding workstream.

Earlier testing encountered context limitations with an Ollama model configured for a 4,096-token context.

The outstanding requirements include investigation of:

- Model-supported context size.
- Effective configured context size.
- Current context consumption.
- Context limits.
- Context compaction.
- Preservation of relevant execution history.
- Potential cognition or context-management policies.

The existing Context display has been improved to show usage relative to configured capacity.

The actual context-management architecture and implementation increments remain to be agreed.

Continuation Control and context management are related but distinct. A continuation policy limits execution activity; context management governs the information available to the model.

## **33. Moderari — Execution evidence**

Previous evidence presentation work established three principal sections:

1. View complete before/after payloads.
2. Provenance, integrity and raw evidence.
3. Field-by-field changes.

The first section should be open by default, with the other two initially collapsed.

Directional terminology should reflect actual interaction direction:

```
Client → Model
Model → Client
```

The evidence must distinguish what arrived at an adapter from what left it.

Raw field-delta counts alone are not sufficiently meaningful to an operator.

Preferred summaries are equivalent to:

```
System prompt added
16 existing messages unchanged
4 request fields changed
```

Full JSON export should remain available.

### **Outstanding CIM evidence**

Persisting the internal CIM representation separately for audit remains an identified requirement.

This should allow investigation of the complete transformation path without conflating:

- Original client payload.
- Internal CIM representation.
- Provider-bound payload.
- Provider response.
- Client-bound response.

Verify which evidence presentation and persistence changes are already present in the latest Moderari package before scheduling further work.

## **34. Repetere — Replay presentation improvements**

The following additional UI requirements were previously identified:

- Show the location of divergence within the replay.
- Provide a tool-call counter.
- Improve the presentation of replay execution metrics.
- Preserve access to the Recorded SEP.
- Preserve trace inspection links.
- Clearly distinguish matched and divergent interactions.

The agreed evidence terminology is:

```
comparison_model_request
comparison_model_exchange
```

Followed by an explicit comparison outcome:

```
MATCHED
DIVERGED
```

The outcome should include the original exchange reference and divergence reason where applicable.

Preserve the existing comparison semantics. Matching tool calls requires matching tool names and arguments, not merely the same tool name.

Verify the current implementation before making additional terminology changes, since portions of this work may already be present.

## **35. Resource utilisation evidence**

The user previously identified the value of recording CPU, RAM and disk utilisation during replay.

Resource constraints can affect:

- Lumen execution.
- Provider responsiveness.
- Physical model loading.
- Inference duration.
- Concurrent execution.
- Tool execution.
- Replay comparability.

This is particularly relevant following the observed Praebere synchronisation and provider timing behaviour.

A future implementation should investigate:

| Resource             | Potential evidence                                |
| -------------------- | ------------------------------------------------- |
| CPU                  | Host utilisation and relevant process utilisation |
| RAM                  | Used, available and relevant process memory       |
| Disk                 | Capacity, throughput and activity                 |
| GPU, where available | Utilisation and memory                            |
| Provider             | Model loading and inference activity              |

The sampling frequency, ownership, persistence schema and association with traces or experiment runs have not yet been agreed.

Resource evidence should be treated as contextual execution evidence, not automatically as proof that resource contention caused a particular behavioural divergence.

## **36. Instrumenta — Future tool service**

Instrumenta remains a future architectural development.

Its purpose is to replace the temporary Pi-based tool host with a dedicated tool service.

The intended responsibilities include:

- Tool provider discovery.
- Tool selection.
- Protocol adaptation.
- Tool execution.
- Support for HTTP, ACP and MCP providers.
- Provider-specific concurrency management.

A Common Tool Interface, CTI, is planned separately from CIM.

Moderari should resolve the available tools into the SEP.

Pontis remains responsible for routing and its existing transport-level watchdog responsibilities.

The current Pontis Pi-specific serialisation mechanism must not be removed prematurely.

Instrumenta is not part of the immediate lifecycle or Continuation Controller implementation.

# **Part VI — Recommended continuation sequence**

## **37. Development order**

1

**PON-LC-01D.2A**

Pontis authoritative termination independence

2

**PON-LC-01D.2B**

Outstanding notification retry mechanism

3

**PON-LC-01D.3A–C**

Receiving-service reconciliation and Praebere typing corrections

4

**PON-LC-01D.4**

Termination integration validation

5

**PON-LC-01E/F**

Lifecycle messages and combined failure testing

6

**PRA-PERF-01**

Shared lock and EMD performance investigation and optimisation

7

**MOD-CC-01C**

Authoritative Moderari Continuation Controller

8

**Pontis and Rogare integration**

Remove independent continuation limits and complete UI integration

9

**Continuation integration validation**

Interactive, replay, concurrent, buffered and streaming execution

10

**Remaining UI and evidence work**

Servire, context management, CIM evidence and resource utilisation

This is the recommended sequence, not a requirement that all independent UI corrections wait until every lifecycle increment is complete.

In particular, the smaller Servire authorisation and Validate button corrections can be developed independently if required.

## **38. Immediate instruction for the next development conversation**

The following can be used as the initial implementation instruction alongside this handover and the validated Pontis source package.

Please review the Lumen development handover and the attached validated Pontis 0.8.11 complete source package.

Continue with **PON-LC-01D.2A — Pontis termination independence**.

The architectural decisions are already agreed. Pontis is the authoritative owner of session termination. Failure by Praebere, Moderari or Vestigare to acknowledge termination must not prevent authoritative session closure or notification of the remaining services.

Separate session closure from downstream cleanup acknowledgement, preserve existing ACP cancellation and finalisation safeguards, and allow release reconciliation against an already-closed session without altering its original closure timestamp.

Reuse existing lifecycle and reconciliation mechanisms wherever possible.

Do not implement the automatic retry worker yet. That belongs to PON-LC-01D.2B.

Do not modify Praebere's shared state lock. That belongs to PRA-PERF-01.

Preserve the reservation reconciliation functionality implemented in PON-LC-01C.

Please implement the changes, add appropriate regression tests, run the available validation tools, and provide the complete updated Pontis source ZIP package, not a patch.

The expected next version is 0.8.12, subject to confirming the source baseline.

Clearly identify any validation that could not be performed.

Do not return another implementation plan in place of the requested implementation.

## **39. Handover limitations and verification requirements**

This handover consolidates the architectural decisions, reported source audit findings, implementation history and outstanding development requirements from our previous discussions.

The following limitations should be recognised:

- The complete source packages have not been reopened and independently audited during preparation of this handover.
- Earlier source audit findings should be verified against the actual packages before implementation.
- The exact Continuation Policy field names, counter definitions and runtime response schema must be taken from the implemented policy model and original requirements.
- The suggested Continuation Controller subdivisions and illustrative UI layouts are recommendations, not previously approved final specifications.
- Some older evidence and UI requirements may already be partially implemented in the latest packages.
- No production source changes have been made during preparation of this handover.
- No tests have been executed during preparation of this handover.

The handover is provided directly in the conversation rather than as a separate Markdown download, to avoid another incomplete file-generation attempt.

**The immediate outstanding deliverable remains PON-LC-01D.2A — the complete, tested Pontis termination independence source package.**

The broader outstanding objective is to complete lifecycle reliability, resolve the Praebere synchronisation dependency, and then establish Moderari as the authoritative Continuation Controller across Rogare, Pontis and Repetere.

**End of handover.**