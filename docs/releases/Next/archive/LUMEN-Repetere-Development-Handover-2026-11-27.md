# Lumen — Repetere Development Handover

**Date:** 27 November 2026  
**Operational baseline:** REC-06F.1A.1  
**Next implementation:** REC-06F.1D.2 (already approved)  
**Target milestone:** Concurrent Replay execution

## 1. Current development position

| Service | Source baseline |
|---|---|
| Repetere | Lumen-Repetere-REC-06F.1A.1.zip |
| Pontis | Lumen-Pontis-REC-06F.1C.zip |
| Rogare | Lumen-Rogare-REC-06F.1B-Cancellation-Fix.zip |
| Praebere | Lumen-Praebere-REC-06E-P01A.zip |
| Moderari | Lumen-Moderari-REC-06C.1.zip |
| Nuntius | Lumen-Nuntius-REC-04A-Mypy-Fix.zip |

Supply current Vestigare source for cross-service recording verification. Three successive Runs of the same Experiment succeeded: normal Replay, Pontis operator End Session during Replay, then normal Replay without restarting Repetere. Evidence: `lumen-servire-operational-2026-11-27T22-30-04ZThree-Replay-Success.log`. Force Close for Repetere remains to be verified separately. REC-06F.1A.1 corrected retained Ask completion state (`Previous Ask is still awaiting completion`).

Mandatory next-package Mypy correction: `tests/test_rcr04_live_tool_integration.py:286: error: "object" has no attribute "status_code" [attr-defined]` (121 source files checked). Correct test typing/narrowing, not production behaviour or validation settings.

REC-06F.1D.1 discussion completed. REC-06F.1D.2 approved repeatedly but not implemented. No subsequent source modifications should be assumed.

## 2. Remaining roadmap

1. REC-06F.1D.2 — combined lifecycle reconciliation implementation.
2. REC-06F.1C.2 — separate Pontis acknowledgement correction before formal verification.
3. REC-06F.1E — cross-service integration verification.
4. REC-06F.2 — lifecycle timeout alignment.
5. REC-06F.3 — recovery persistence hardening.
6. REC-06G — configuration locking refinement.
7. REC-06H — Repetere-owned Run cancellation.
8. REC-07 — SEP distribution and New Setup execution.
9. REC-08 — fixed SEP reuse.
10. REC-09 — Original Setup migration to common execution path.
11. Concurrent Replay architectural alignment and implementation; Fiducia integration and endurance verification.

Later increments already have some supporting implementation; audit actual source rather than duplicate it.

## 3. Architectural invariants

Pontis owns session establishment, identity, transport and termination; Praebere owns provider/model discovery, reservation, loading/unloading and release; Moderari owns SIE, execution, Adapter/Filter resolution and SEP validation/materialisation; Vestigare owns recording/finalisation; Repetere owns Experiment configuration, Run execution, comparison, canonical context and evidence; Fiducia owns scheduling; Nuntius owns control messaging; Rogare owns interactive client execution.

One immutable provider/model per session; distinct Pontis session per Run; fixed configuration per locked Experiment; independently attributable evidence; Repetere treats SEP as opaque, Moderari/SIE alone validates semantics; terminal execution evidence immutable; no ownership release before confirmed cleanup; no automatic resumption of interrupted execution; no legacy pre-SEP compatibility; preserve functioning Original Setup throughout.

# Part I — Lifecycle reconciliation and stabilisation

## 4. REC-06F.1D.2 — approved combined implementation

Former D.2, D.3 and D.4 are combined. Deliver one complete Repetere package, including regression tests. Recover missed initial/final/both termination notifications, restart during execution/finalisation, temporary service unavailability, MongoDB cleanup failures and incomplete Experiment ownership resolution. Do not change comparison, context construction, tools or terminal evidence.

### Existing capabilities (reported in prior audit; verify against source)

- `app.py`: `_reconcile_interrupted_runs()` — startup retry task, initial 5 seconds, exponential backoff capped at 30 seconds, shutdown cancellation, exits when recovery complete.
- `ReplayRuntime.recover_interrupted_runs()`, `recover_run()`, `_settle_terminal_cleanup()`, `_settle_standalone_cleanup()`.
- `MongoReplayRunRepository.update_cleanup()`; `MongoReplaySessionRepository.resolve_run_cleanup()`.
- Extend existing mechanisms, not a competing subsystem.

### Authoritative Pontis enquiry

`\obt pontis session status` with session identity in Nuntius envelope. Verify exact response schema and permissions in REC-06F.1C. Reported fields: `session_id`, `origin`, `state`, `execution_active`, `release_state`, `in_flight_requests`, `closed_at`, `closure_reason`, `closed_by`, `forced`, `last_error`. Query individual session, validate identity, ownership, state and closure evidence.

| Pontis state | Locally executing Run | Interrupted/terminal Run |
|---|---|---|
| established / active_execution | Leave unchanged | Request normal closure |
| closing / release_pending | Stop further execution; await closure | Retry or await authoritative closure |
| closed | Terminate local execution and reconcile | Reconcile outstanding cleanup |
| 404 unknown / 410 absent | Do not infer closure | Retain recovery requirement |
| Timeout/unavailable | Do not infer closure | Retry |
| Invalid/mismatched response | Reject | Retain recovery requirement |

Local execution requires valid current task ownership, not merely persisted RUNNING. Verify reported HTTP 410 `pontis_session_absent` behaviour. Unknown/absent session must remain unresolved unless authoritative closure evidence already persisted. Pontis restart can lose in-memory registry while Praebere reservations, Moderari state and Vestigare recordings remain. Absence of transport does not prove cleanup. Durable Pontis registry is outside this increment.

## 5. Reconciliation timing

Approved event-driven termination plus five-second watchdog and 30-second periodic reconciliation. Proposed configuration names (verify existing conventions):

```yaml
reconciliation:
  enabled: true
  startup_delay_seconds: 5
  interval_seconds: 30
  termination_confirmation_timeout_seconds: 5
```

Startup discovers interrupted Runs, incomplete cleanup and unresolved Experiment ownership; recover without restarting execution. Periodic service-lifetime task: idle/no recovery means no external requests; do not interfere with valid preparation; check active Run session; check finalising/recovery-required Runs; no monitoring of completed cleanup. Fiducia must not implement separate recovery.

On `session terminating`, stop execution, acknowledge and start watchdog for exact Run/session. On `session terminated confirmed`, cancel watchdog and finalise normally. If five seconds elapse, query Pontis status; timeout is not failure evidence. Closed means reconcile; pending/unavailable means retain cleanup state and retry periodically. Duplicate initial notifications must not indefinitely postpone watchdog; late confirmation and watchdog must be idempotent. No manual recovery UI currently exists; defer to UI overhaul.

## 6. Repository and persistence requirements

Replace bounded `list_runs(limit=1000)` filtering with dedicated queries for incomplete lifecycle/cleanup, Run by Pontis session, Experiments retaining Run ownership and conditional lifecycle updates. Appropriate indexes; no unrelated schema redesign.

Required order: confirm Pontis closure; confirm applicable Vestigare finalisation; persist completed Run cleanup; conditionally resolve Experiment ownership; return Experiment to appropriate available state. Recover gap A (Run cleanup saved but ownership update failed); prevent gap B (ownership released before cleanup persisted), handle existing inconsistent records conservatively. Pontis closure alone does not prove Vestigare acknowledgement. Retain recovery if applicable recording finalisation unconfirmed.

Preserve terminal outcome, completion timestamp, failure/termination reason, comparisons, divergence, tools, canonical context, source and child Trace identity. Use evidence-safe updates. Persisted RUNNING interrupted by restart becomes interrupted; externally terminated active Run becomes terminated; existing terminal outcomes unchanged.

`terminate_by_pontis()` reportedly relies on `_active_run` and `_last_run`; resolve persisted Run by session after restart, validate ownership, do not recreate execution state.

## 7. Isolation and races

Preserve REC-06F.1A.1 protections: dispose old AskCompletionSignal, fresh signal for new Run, clear armed index, retired waiter cannot clear replacement state, stale task callbacks cannot mutate replacement Run. Capture Experiment/Run/session before async request; avoid holding execution lock across network calls; revalidate identity and ownership before applying; conditional writes; discard stale responses. No general concurrency redesign yet.

## 8. Acceptance criteria and delivery

| Scenario | Expected |
|---|---|
| Normal two-phase termination | Unchanged |
| Missed initial | Periodic detection |
| Missed final | Five-second watchdog |
| Both missed | Periodic recovery |
| Confirmation within five seconds | Cancel watchdog |
| Late/duplicate confirmation | Idempotent finalisation |
| Restart during execution | Recover interruption, no automatic Replay |
| Restart during cleanup | Resume cleanup |
| Pontis unavailable | Retain and retry |
| 404/410 | No inferred closure |
| Mismatched identity | Reject |
| Run cleanup saved, Experiment update fails | Resolve later |
| Vestigare finalisation fails | Retain recovery |
| Delayed response | Cannot mutate replacement Run |
| More than 1,000 historical Runs | Old incomplete Runs discoverable |
| Repeated reconciliation | Idempotent |
| Normal Original Setup | No regression |
| Replay after termination | No retained Ask signal |
| Mypy error | Corrected |

Deliver `Lumen-Repetere-REC-06F.1D.2.zip` with full source, tests, notes and configuration. No Pontis, Fiducia or UI changes in this increment.

## 9. REC-06F.1C.2 — Pontis correction

`src/lumen_pontis/http/proxy.py`, `_notify_originating_client_termination()`: plain-text HTTP 500 caused JSONDecodeError. Handle unsuccessful HTTP status and non-JSON before structured acknowledgement validation. Preserve two-phase notification, identity checks, release/termination ordering, authoritative closure semantics. Notification failure is distinct from closure failure; do not make owner acknowledgement mandatory for Pontis closure.

## 10. REC-06F.1E — Formal integration verification

Test normal Rogare and Repetere, operator End Session and Force Close for both, subsequent Replay without restart, missed final/both notifications, Repetere restart, Pontis unavailable, termination during reservation, late model response, scheduled sequential Replays. Collect service logs and MongoDB `experiments`, `experiment_runs`, `trace_recordings`, `trace_messages`, `replay_context_reconciliations`, Moderari evidence and Praebere runtime state. Verify identities, reservation release, Moderari release, recording finalisation, ownership resolution, immutable evidence, no unexpected 5xx/ASGI exceptions. Late physical model inference is not a defect; reject/dispose late results without recording against terminated or replacement Run.

## 11. REC-06F.2 — Timeout alignment

Audit Repetere preparation/execution/cleanup/reconciliation, Pontis lifecycle/downstream control, Praebere reservation/activation/release, Moderari execution/termination, Nuntius forwarding, Pi ACP tools/continuation and Vestigare finalisation. Distinguish transport timeout, execution deadline, watchdog and periodic interval. Do not indiscriminately increase timeouts. Agree values after source audit; handle uncertain outcomes without assuming remote work stopped.

## 12. REC-06F.3 — Persistence hardening

Review durable Run creation vs ownership claim, Pontis establishment vs assigned identity persistence, uncertain external outcomes, cleanup vs ownership, notification persistence failures, durable closure evidence and independent restarts. Pontis registry persistence remains a potential improvement, not approved D.2 work. Do not introduce distributed/Mongo transactions without identifying actual failure windows and deployment requirements.

# Part II — Configuration and execution alignment

## 13. REC-06G — Configuration locking

Experiment owns mode, required provider/model, selected profile, fixed SEP and lock/materialisation metadata. Multiple Experiments may share source Trace. Temporary lock during preparation; if failure before First Ask, release only after confirmed cleanup. Permanent lock durably persisted BEFORE First Ask dispatch; if persistence fails, do not dispatch. Failure after submission does not unlock. Changes require separate Experiment. Reuse `claim_preparation`, `lock_configuration`, `resolve_run_cleanup` and existing REC-06D/E conditional lifecycle management.

## 14. REC-06H — Repetere-owned cancellation

Identify exact Experiment/Run; stop further Asks/tools; dispose Ask signal; request Pontis authoritative closure; preserve evidence; confirm recording finalisation; persist cleanup; release ownership only when confirmed. Do not release Praebere directly. Pontis End/Force Close remain Pontis-owned. Fiducia schedule cancellation differs from active Run cancellation. API/UI contract remains to agree.

# Part III — New Setup and fixed SEP

## 15. Setup modes

Original Setup uses recorded provider/model and SEP; New Setup uses researcher-selected provider/model and profile, materialises SEP on first Ask. Both use source Trace and fixed SEP on subsequent Runs. Preserve Original Setup while introducing New Setup first; ultimately common execution path.

## 16. Existing preparation capabilities

Session-independent `\obt praebere model execution-profiles <provider> <model_name>`: no session, reservation, loading, profile registration, SEP or recording. Praebere builds EMD; Moderari common Adapter/profile applicability logic.

Standalone `\obt pontis session start [cwd-b64url <encoded-directory>]`: no reservation, activation or ACP session. Repetere directly reserves via `\obt praebere model select <provider> <model_name>` with session identity; validate acknowledgement identity/model/profiles. Register `\obt moderari execution profile select <identity>` only if applicable; no substitution.

Existing modules: `infrastructure/pontis_session.py`, `praebere_model.py`, `standalone_preparation.py`, `nuntius_control.py`. Durable session assignment, cancellation-aware preparation, authoritative cleanup and uncertain recovery already supported. New Setup execution gated until SEP distribution complete.

## 17. REC-07 — SEP distribution and New Setup execution

1. Durable Run and Experiment claim.
2. Pontis session establishment; persist assigned identity.
3. Praebere reservation and applicable profiles.
4. Validate/register selected profile with Moderari.
5. Establish Vestigare recording.
6. Persist permanent configuration lock.
7. Submit First Ask **directly to Moderari, not Pontis** (explicit user decision).
8. Moderari/SIE validates/materialises immutable SEP.
9. Moderari distributes same SEP to Vestigare and Repetere.
10. Both persistence acknowledgements required before First Ask execution proceeds.
11. Execute Replay, record evidence; Pontis coordinates termination; Repetere finalises lifecycle.

Existing `\obt vestigare session plan <JSON>`; proposed `\obt repetere session plan <JSON>` requires contract audit. Moderari identifies required Repetere acknowledgement without adding owner metadata to SEP. Repetere maps session to Run/Experiment and persists fixed SEP before acknowledgement. No execution if required acknowledgement fails. Repetere validates structure/association/integrity, not Adapter, Filter, System Prompt, tool, CIM or execution mode semantics.

Experiment configuration hash excludes session identity; Vestigare full SEP hash includes it and remains unchanged. Retain fixed SEP even if subsequent execution fails. Unavailable selected profile fails preparation and triggers cleanup. Policy for edited profile between staging and first materialisation remains to confirm. Enable New Setup Start/Run again only after backend verified.

## 18. REC-08 — Fixed SEP reuse

New Run/claim, new session, reserve fixed model, retrieve Experiment SEP, register recorded SEP rebound to new session, First Ask directly to Moderari, SIE validates, Vestigare acknowledges, execute and finalise. Reuse existing Original Setup recorded-SEP registration. Do not reselect named profile, substitute versions, remove unavailable components, change model, regenerate prompt or change tools. Missing/incompatible executable versions cause structured rejection; fixed SEP unchanged. Verify after profile edited/deleted, with exact components available and unavailable.

## 19. REC-09 — Original Setup common path

Read source SEP directly from MongoDB `trace_recordings.session_execution_plan` and `execution_plan_sha256`; relevant `repositories/recordings.py`, `domain/recording.py`, `services/replay_runtime.py`, `_register_original_setup(...)`. Copy recorded SEP into Experiment configuration; New Setup materialises on first Run; both then use common fixed-SEP preparation/execution. Setup mode retained for provenance. Do not remove working Original Setup until replacement verified.

# Part IV — Concurrent Replay execution

## 20. Concurrency model

Multiple Experiments, including same source Trace, may execute simultaneously in one Repetere service. One active Run per Experiment remains atomically enforced. Distinct session, canonical context, tool execution, recording, cancellation, cleanup and evidence per Run. Shared API/repositories/settings; independent mutable execution contexts. Exact class structure remains to agree.

## 21. Required source audit

Inventory every mutable attribute and assign service, Experiment, Run, session or Ask ownership. Known examples `_active_run`, `_last_run`, `_execution_task`, `_ask_completion`, `_awaiting_ask_index`, `_fork_response` are not exhaustive.

Run-specific: execution task/coordinator, Ask signal/index, canonical history, reconciliation state, source cursor, comparison/divergence/fork response, tool ID mappings, parked provider requests, ACP association, cancellation, recording, watchdog and cleanup. Experiment-specific: fixed configuration and active Run ownership. Shared: repository connections/settings.

Audit global locks; use service registry lock only for registration/removal, atomic Experiment claim, Run lifecycle lock, conditional repository updates. No shared lock across inference/tools/long network operations.

## 22. Proposed concurrency increments (not approved identifiers)

| Increment | Scope |
|---|---|
| CR-01 | Source audit, mutable state/locks/routing/persistence inventory across services |
| CR-02 | Independent Run contexts, retain single-Run restriction initially |
| CR-03 | Explicit session-to-Run routing, lifecycle isolation, no global fallback |
| CR-04 | Independent ACP/tools/context/parked requests/Ask signals/divergence |
| CR-05 | Enable concurrent Experiments, retain one active Run per Experiment |
| CR-06 | Fiducia scheduling and concurrent lifecycle integration |
| CR-07 | Concurrent verification and endurance testing |

Establish isolation, verify sequential regression, then enable concurrency. Any service-wide concurrency limit requires agreement.

## 23. Cross-service dependencies

- Pontis: unique sessions, independent lifecycle/ACP, owner-specific notifications, session routing/release, termination cannot affect another session.
- Praebere: shared model reservations where supported; never unload while another session needs model; different model/provider resource constraints. Concurrent Replays need not imply simultaneous physical inference.
- Moderari: independent SEP, Adapter/Filter runtime, context, mode, tools, processing and release; shared definitions must not share mutable runtime state.
- Vestigare: concurrent recording across sessions, one recording per session lifetime, no recording after termination, no automatic resumption, preserve evidence. Verify actual concurrent Repetere recording.
- Nuntius: correct origin/session and response association under concurrent control requests.
- Rogare: independent interactive sessions alongside Replays subject to provider resources.

## 24. Context and recording invariants

RCR duplicate policy within each Run: same tool-call ID/name/arguments/result retains existing interaction and skips duplicate with warning; same ID conflicting name/arguments/result rejects integrity conflict; new ID appends. Never deduplicate across Runs. Preserve overlap/conflict diagnostics.

RCR-05 exhaustive append-only forensic evidence without changing context builder: raw original Trace, model messages, complete Pi ACP interactions, tool ID mappings, prior/incoming/rebased/resulting canonical context. Independent human/script reconstruction, no automated self-verdicts.

Preserve `comparison_model_request`, `comparison_model_exchange` and explicit post-comparison MATCHED/DIVERGED outcome. Tool match requires names AND arguments. Vestigare records Replay as actually conducted across matched and divergent interactions; when matched and original response returned, record that authoritative response. Internal Pi ACP provider/proxy traffic must not contaminate authoritative Trace.

## 25. Filesystem isolation — unresolved

User suggested reading original directory with isolated writes; not approved implementation contract. Consider independent copies, Git worktrees, copy-on-write, containers or read-original/write-isolated overlays preserving read-after-write. Shared directories risk cross-Run interference. `bash` and general execution can write; isolating only explicit write/edit tools insufficient. Pi safePath workspace containment temporarily acceptable; long-term arbitrary OS/container-permitted paths. Security containment differs from experimental isolation. Agree policy before concurrent write-capable research Replays.

## 26. Fiducia

Schedule fixed Experiment configuration, one active Run per Experiment, independent concurrent Experiments when supported, respect resources/limits, distinguish execution completion from cleanup, do not start while RECOVERY_REQUIRED, no automatic restart of interrupted Run, preserve history. Use Repetere reconciliation rather than duplicate. Schedule cancellation and active Run cancellation distinct; exact policy to agree; do not bypass Repetere/Pontis.

## 27. Concurrent acceptance criteria

- Two Experiments with same/different source Trace, same/different models, Original and New Setup simultaneously: independent Runs, correct fixed SEP and resources.
- Simultaneous Start for same Experiment: only one claim succeeds.
- One diverges while other matches; both use tools: independent evidence and context.
- Terminate one while other executes; missed confirmation, late response, recording failure: only affected Run changes.
- Release shared model: retain while another needs it.
- Restart with multiple incomplete Runs: independent persisted recovery.
- Rogare alongside Replays; concurrent recording: correct session/Trace associations.
- Repeated schedules: no progressive contamination; concurrent filesystem writes consistent with agreed policy.

Verification progression: sequential regression after isolation; two concurrent without tools; two with tools; different configurations; terminate one; inject missed notifications/service failures; Rogare alongside; extended Fiducia endurance; independent persisted evidence reconstruction.

# Part V — Development discipline and deferred work

## 28. Delivery process

Inspect latest actual source, reuse capabilities, confirm scope, modify only necessary files/services, preserve behaviour, add tests, run available verification, deliver complete ZIP with notes and limitations, live verification before progressing where required. Standard local commands:

```powershell
pytest
ruff check .
mypy src tests
```

Do not claim unexecuted tests passed. Disclose missing PyMongo/Ruff/Mypy or other dependencies; distinguish actual checks from local checks required. Verify ZIP integrity. Never mix service baselines.

## 29. Deferred UI

Primary Start/Run again before Edit configuration; consistent action dimensions/alignment/enablement; manual recovery; cancellation controls; multiple active Experiments/Runs; visible recovery status; preserve source Trace → Experiment → Run/child Trace hierarchy; forensic evidence export/inspection; distinguish selected profile and fixed SEP. No unrelated UI redesign in D.2.

## 30. Instrumenta

Future dedicated tool service replacing permanent Pi dependency. Moderari owns declarations/configuration, Pontis session-specific routing, Instrumenta discovery/resolution/protocol adaptation/execution; external HTTP/MCP/ACP providers. CTI distinct from CIM. Preserve protocol-independent schemas/contracts. Not prerequisite for D.2 or necessarily initial concurrency; avoid further Pi coupling.

## 31. Outstanding decisions

Pontis durable registry; cross-service timeout values; crash-consistency guarantees; cancellation API/UI; SEP acknowledgement protocol; edited profile before first materialisation; concurrent context class structure; maximum concurrency; filesystem isolation; Fiducia cancellation semantics; manual recovery UI/authorisation; Instrumenta migration. None blocks approved D.2.

# Part VI — Immediate continuation

## 32. Instructions for next conversation

Attach `Lumen-Repetere-REC-06F.1A.1.zip` and `Lumen-Pontis-REC-06F.1C.zip` plus this handover. Proceed directly with REC-06F.1D.2; already approved, combined implementation/triggers/recovery. Inspect actual source, reuse recovery capabilities, implement authoritative status, persisted Run/Experiment discovery without 1,000 limit, startup 5s, periodic 30s configurable, termination watchdog 5s, persisted session lookup, correct cleanup order, idempotent ownership, immutable evidence, Run isolation, regression tests and Mypy correction. Unknown/absent session is not closure without persisted authoritative evidence. No Pontis/Fiducia/UI changes. Deliver full `Lumen-Repetere-REC-06F.1D.2.zip`, notes, tests and actual verification/limitations. Do not repeat approval unless source reveals material conflict. Continue roadmap through concurrent Replays.

## 33. Consolidated status

| Increment | Status |
|---|---|
| REC-02, 03, 04/04A, 05/05A/05B | Implemented and verified |
| REC-06A | Audit completed |
| REC-06B.1/B.2, C.1/C.2, D | Implemented and verified |
| REC-06E | Supporting implementation; confirm exact coverage from source |
| REC-06E-P01/P01A, P02/P02A | Implemented and operationally verified |
| REC-06F.1A | Implemented |
| REC-06F.1B, 1C | Implemented and verified |
| REC-06F.1A.1 | Implemented and operationally verified |
| REC-06F.1C.2 | Outstanding |
| REC-06F.1D.1 | Architectural discussion completed |
| REC-06F.1D.2 | Approved; implementation outstanding |
| REC-06F.1E, F.2, F.3, G, H | Outstanding |
| REC-07, 08, 09 | Outstanding |
| Concurrent Replay | Planned; implementation outstanding |
| Fiducia alignment | Outstanding |
| UI overhaul | Deferred |

## 34. Limitations

This Markdown rendition consolidates the preceding handover, retaining its substantive requirements and converting diagrams to text. REC-06F.1D.2 was not implemented despite repeated approval. Earlier audit findings are carried forward, not independently re-audited here. Verify actual baseline packages and source contracts before modification. CR-01–CR-07 are proposed, not approved identifiers. Some later increments already have supporting implementation; avoid duplication. No production source changes were made preparing this handover.

**Principal objective: reliable, reproducible and independently verifiable Replay execution before enabling concurrent research Experiments.**
