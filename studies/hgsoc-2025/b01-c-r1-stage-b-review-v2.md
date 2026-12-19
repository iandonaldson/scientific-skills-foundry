# B01-C v0.1 revision 1 · Independent review of Stage B proposal v2

Scientific Evaluator · 2026-12-19 UTC · PLANNING · Document inspection only

**Design verdict — PASS.** Both findings in the [original review](b01-c-r1-stage-b-review.md) are resolved in v2. **Execution — BLOCKED.** The record establishes neither operational readiness nor a Stage B grant. This verdict makes no claim that any facility enforces the proposed controls.

## Evidence

In a fresh session I used `git rev-parse HEAD` to identify the reviewed commit. For each row I compared `git show <commit>:<path> | shasum -a 256` with `shasum -a 256 <path>` and the recorded digest. All three raw Markdown comparisons matched.

| Document | Commit | SHA-256 |
|---|---|---|
| [Proposal v2](b01-c-r1-stage-b-proposal-v2.md) | `3045c71b14e5955d7af9bf9ab7906732633d2c32` | `35ee9270495c26d5ac47b054f2c2d76e212060865d26681ffe661f0910d24faa` |
| [Original proposal](b01-c-r1-stage-b-proposal.md) | `8b83a65a16a35a2908def395ed4719fdde66138f` | `c69188c1700c9583ac61217c6a91faf6c4719e37847d27fa362c326b64c7ca3e` |
| [Specification](b01-c-specification-r1.md) | `1e81422900cc476e6ec5f660dd17f649cfaaebb0` | `782c15c7dfac8ab0c02a3d5b07b596c4989f79bdeffe3ec51301c14d356abc62` |

I assessed v2 against the [custody rules](b01-c-r1-custody-proposal.md#protect-the-evidence), [snapshot requirements](b01-c-r1-readiness.md#3--protected-snapshot) and [harness boundaries](../../documents/harness-design.md#codex-boundary). I accessed no private evidence and ran no probes or tests. There are no measured results or protected benchmark digest to report.

## Findings

1. **Exclusive promotion — resolved, lines 37–45.** The analyst in the earlier counterexample must now be denied promotion of their own eligible sealed submission. Each route requires a verified custodian control and attributable refusals for every other effective context, including the owner. Fresh equivalent destinations, independent inventories and unchanged originals rule out a duplicate target or failed submission as proof. Direct creation and verification bypass receive separate scrutiny. The combined appointment requires enforceable separation in both directions, including inherited groups, delegation, shared sessions, overrides and context switching. Unaccounted powers or inability to demonstrate separation block the run.
2. **Handoff evidence — resolved, lines 47–62.** Six separate destinations under one policy distinguish the valid control from five rejections. An extra entry fails count even with the valid file present. Renamed identical bytes fail name. A symbolic link fails type without traversal. One extra byte within quota fails length before digest. Changed bytes at the correct length and name reach the digest check. Each case requires termination of all writers and stable staging before validation. Only the valid case permits verified read-only release. For every rejection the witness must be able to reconcile the first failure, ordered events, inventories and restricted view through closure to exclude even temporary access to either object, partial transfer, comparison or result. A quota event or empty final directory cannot satisfy this requirement.

## Conditions before execution

- **Independence and facilities, lines 13–18 and 66.** Confirm privately that a second person independent of operations and development can inspect evidence directly and sign the same digest in a separately protected destination. Verify independent control of retention and audit settings and exclude operator impersonation or replacement of findings. Document the existing offline facility, equivalent identities, authorised diagnostics, encrypted storage, backup, isolated restore, retention, incident handling and revocation. The witness verifies operations only.
- **Feasibility, lines 20–35.** Predeclare and cost every serial operation and record within one zero-spend session with no retries. Show that checks, recovery and expiry fit 50 minutes and closure fits the reserved 10 even on early stop. Account for one CPU, 512 MiB RAM, 100 MiB working space including restore, 10 MiB evidence including backup, 4 KiB per marker or stream and 60 seconds per diagnostic. External enforcement and complete evidence are both required. Defer if either cannot fit. A socket refusal alone cannot establish offline isolation across inherited channels and process contexts.
- **Authority and stops, lines 64–70.** Require a separate signed, expiring private Stage B grant binding the exact plan, actors, operations, limits and stop responsibilities. Stop immediately on contradicted controls, incomplete evidence, unexpected access, unexplained failure, threatened overrun or any listed safety or authority trigger. Preserve failures, distinguish proven violations from inconclusive coverage, and require fresh authority for any repeat. Only evidenced, predeclared denials and bounded limit events count as successful checks.

The original FAIL remains on record. The revision 1 specification PASS stands. Benchmark approval still requires independent positive review of the frozen package and an owner decision on the same digest, scope and budget. B01 revision 0 and FREQ-01 remain blocked. This review grants no execution, later stage, implementation, automation, merge or release.
