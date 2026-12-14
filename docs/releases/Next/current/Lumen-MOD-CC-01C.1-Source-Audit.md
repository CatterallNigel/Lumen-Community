# MOD-CC-01C.1 — Continuation Controller source audit

## Praebere validation

The concurrent Repetere and Rogare run validated the selected-provider catalogue reuse in Praebere 0.1.21. The sessions both received termination acknowledgements, and Praebere recorded 0.0 ms of global lock wait in the measured paths. Rogare finished selection 4.76 seconds before the replay model finished loading.

| Measurement | 0.1.20 | 0.1.21 |
| --- | ---: | ---: |
| Rogare BotPsy reservation | 9.335 s | 0.680 s |
| Repetere MiniCPM5 reservation | 8.001 s | 0.569 s |
| Rogare EMD construction | 5.761 s | 4.1 ms |
| Repetere EMD construction | 5.033 s | 84.9 ms |

The replay model activation still took approximately 12.37 seconds. This run validates the catalogue change under overlap. Independent progress during activation or release requires a targeted test that starts the competing reservation while the physical operation is in progress.

## Policy source and scope

Moderari 3.2.14.35 resolves the policy before SEP registration and stores the configuration as the versioned `continuation-policy` Filter reference in the SEP. `continuation_policies.py` validates the schema and `emd_handover.py` resolves or preserves the snapshot. Use the accepted SEP for both interactive and fixed-SEP execution. A current default policy update must have no effect on an accepted fixed SEP.

| Mode or field | Current contract |
| --- | --- |
| `NONE` | Disables policy limits. Execution accounting, evidence and lifecycle controls still apply where supported. |
| `CONFIGURED` | Holds the soft and hard continuation thresholds, maximum Ask duration, loop detection and finalisation settings. |
| Defaults | Advisory after 16 individual tool calls, session termination after 32, maximum Ask duration 7,200 seconds, repeated-failure threshold 3 with the displayed repetition mode set to ADVISORY, and controlled finalisation disabled. |
| Tool-call count | Use the existing soft and hard threshold fields to count individual tool calls. A response containing three tool calls consumes three calls. |
| `ADAPTERS_DISABLED` | Uses an opaque native relay and receives no continuation-policy Filter snapshot. |

## Runtime requirements

Moderari owns the continuation decision and uses the policy already resolved into the SEP. If the selected Execution Profile's filters omit a Continuation Policy, SEP preparation supplies the configured default. An explicit None disables policy enforcement. Fixed-SEP replay uses the saved policy.

- Start a fresh counter, repetition tracker and elapsed timer at Moderari's existing Ask boundary. Carry that state through model and tool exchanges within the Ask.
- Account for each logical tool call once, including each call in a multi-call response. Use existing call and execution data to deduplicate retries and streaming events.
- At the soft threshold, send the advisory to the client and allow the Ask to continue.
- At the hard limit, prevent further tool use, initiate session termination through Pontis's lifecycle and inform the client of the policy reason.
- Track consecutive repetitions of the same tool call and use the configured repetition threshold. The screenshot shows ADVISORY with threshold 3. The stated session-termination behaviour corresponds to ENFORCED. Confirm whether Default should switch to ENFORCED and whether identical calls count regardless of outcome or only following a failed result.
- Enforce the maximum elapsed time across the whole Ask, including time spent waiting for model responses and tool results.
- Remove the existing fixed caps in Pontis and Rogare when Moderari's decisions are wired through those paths. Reuse the same accounting for Repetere.

## Next increment

Use the existing Moderari Ask boundary and tool activity to add per-Ask accounting and timing. Verify the buffered and streaming delivery points where Moderari can prevent a call from exceeding the allowance. Test the advisory, hard-limit session closure, consecutive repetition, elapsed deadline and reset on a subsequent Ask. Carry the policy reason to the client through the established lifecycle path.

## Verification

Moderari's existing continuation-policy, continuation-SEP and session-reconciliation tests passed (12 tests). This increment is a source audit. Runtime enforcement and cross-service protocol validation are subsequent increments.
