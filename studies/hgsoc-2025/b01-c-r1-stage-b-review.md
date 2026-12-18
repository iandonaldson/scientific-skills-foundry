# B01-C v0.1 revision 1 · Independent Stage B proposal review

Scientific Evaluator · 2026-12-18 UTC · PLANNING · Document review only

**Design verdict — FAIL.** The required observations could all be recorded without establishing exclusive custody of promoted copies. Return the proposal for revision and fresh review. **Execution — BLOCKED.** The public record establishes neither the prerequisites nor a grant. No isolation failure has been observed in a facility.

## Evidence and scope

In a fresh session I compared the following raw Markdown files with their committed versions using `git show <commit>:<path> | shasum -a 256` and `shasum -a 256 <path>`. Both pairs matched.

| Document | Commit | SHA-256 |
|---|---|---|
| [Stage B proposal](b01-c-r1-stage-b-proposal.md) | `8b83a65a16a35a2908def395ed4719fdde66138f` | `c69188c1700c9583ac61217c6a91faf6c4719e37847d27fa362c326b64c7ca3e` |
| [Specification](b01-c-specification-r1.md) | `1e81422900cc476e6ec5f660dd17f649cfaaebb0` | `782c15c7dfac8ab0c02a3d5b07b596c4989f79bdeffe3ec51301c14d356abc62` |

I compared the proposal with [custody requirements](b01-c-r1-custody-proposal.md#protect-the-evidence), [readiness gates](b01-c-r1-readiness.md#3--protected-snapshot) and [harness boundaries](../../documents/harness-design.md#codex-boundary). No private material, demonstration, tests or measurements were involved. No protected benchmark digest is available for review.

## Required changes

1. **Check who can promote evidence.** Line 30 requires the custodian to promote a verified copy. The cross-role denials concern new submissions to other roles' destinations. An analyst could be unable to write anyone else's submission yet still hold separate permission to promote their own submission into protected storage. All listed submission checks and the custodian's positive control could succeed. The custody proposal reserves promotion to the custodian. Require the effective access matrix to cover promotion separately, with an authorised control and evidenced denial for every other effective role. Include the owner decision context and account for inherited powers under the combined appointment. If the contexts cannot be distinguished, defer until the conflict is resolved.
2. **Make rejection evidence unambiguous.** Line 33 permits an oversized *or* unexpected marker. A file with both a wrong name and wrong digest can be rejected solely on name even if the transfer ignores content. Require separate inert cases for a wrong digest at the correct name and length, wrong length, wrong name, link and extra file. Record the rejection cause and absence of release for each, alongside the valid control. A nested output quota refusal on line 32 cannot establish a transfer check. Keep every case within the outer limits and use only already permitted diagnostics. Block any case that cannot be represented safely.

## Safeguards and remaining decisions

- Lines 13–16 and 38–42 require independent control of audit and retention, a separate witness with direct access to evidence and a signed finding on the same digest. These are appropriate conditions for combined duties. Confirm privately that the operator cannot alter those controls, act as the witness or replace the finding. The witness cannot supply the later scientific verdict.
- Lines 26–35 distinguish deliberate denial from absent targets and unrelated errors. Preserve the workload exclusions, positive controls, external enforcement, termination of all writers before handoff, isolated restore and expiry checks. A local socket refusal supports only the policy and operation observed. Bind the offline claim to effective policy coverage of all permitted process contexts and inherited channels. Never contact an endpoint.
- Before any grant, document existing authorised facilities, equivalent identities, diagnostic rights, protected evidence and backup, retention, recovery, revocation and stop responsibilities. Enumerate operations and expected events. Show that staging, checks and recovery fit the first 50 minutes and closure fits the reserved 10, including evidence preservation on early stop. Account for all copies and logs within the proposed caps. Feasibility remains unmeasured.
- Require a separate signed, expiring Stage B decision on the revised plan. Preserve failed or incomplete evidence privately, stop on adverse or unexplained outcomes and require fresh authority for any repeat. Even a future pass applies only to the demonstrated configuration. It grants no later stage, implementation, candidate run, automation, merge or release.

The specification-only PASS and exact aggregate targets remain unchanged. Benchmark approval stays on hold pending the full protected package, independent review and owner decision. B01 revision 0 and FREQ-01 remain blocked.
