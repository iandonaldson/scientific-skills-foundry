# Proposed slices for human review

2026-12-17 · Planning only. All slices proposed, none authorised. [Benchmark register and R01–R12 audit](../studies/hgsoc-2025/evidence.md) · [Domain backlog](../studies/hgsoc-2025/cgas-product-description.md)

## First scientific decision

Approve for independent specification review **FREQ-01, prevalence of one binary event among assessed samples**. A researcher can answer “How many tumours have this published label, out of how many assessed?” It tests a scientific denominator and yields a reusable result for frequency comparisons. Cohort counting alone tests metadata. Starting with an association would require unresolved statistical choices. This is a precursor to CGAS F01, not the complete inferential capability.

### FREQ-01 contract proposal v0.1

- A portable SKILL.md explains applicability, required one-row-per-independent-unit design, recipe, failure modes, interpretation and provenance. Prefer a pinned existing reader and standard count operation (candidate R readxl and base table). Compare supported versions, licence, lockfile and Linux footprint before approval. Use an adapter only for missing contract checks. No custom statistics or workflow engine.
- Proposed CLI surface `event-prevalence --input FILE --sheet NAME --id COLUMN --event COLUMN --positive LABEL --negative LABEL`. Accept one local XLSX with a literal header row and text cells in the two selected columns. Require unique headers, distinct selectors and labels, nonempty sample IDs unique across the sheet, exact case-sensitive values and at least one observation. Reject formulas in selected cells, missing or unexpected labels, edge whitespace, duplicate IDs, empty rows within the data range and ambiguous selections. Ignore unrelated columns. No imputation, filtering, pooling repeated measures or rescaling. No weights. Input trust and archive expansion limits enforced outside the parser.
- Output UTF-8 JSON object v0.1 with schema_version, event, positive_label, negative_label, n_assessed and n_positive. Nonnegative integers with n_assessed positive and n_positive at most n_assessed. The exact fraction is the prevalence. Derive displayed percent from that fraction only. No sample identifiers in results or diagnostics. Exit 0 on success, 2 on invalid input, 1 on execution error. On error emit a reason code to stderr and no result. Separate run manifest records original bytes digest, sheet, selectors, parameters, command, package and environment versions, commit, clock, resource use and output digest.
- Study recipe alone selects S, Supplementary Data 1, Sample, HRDetect, Present and Absent. B01 must yield 181/324. Require a second invocation selecting WholeGenomeDuplication to yield 158/324 with the identical binary. Comparator v1 checks schema, literal event and labels, exact counts, no extra fields, source and run binding. Fail any difference. These are prevalence checks on published predictions, with no inference about HRDetect accuracy or patient prognosis.
- Before implementation, evaluator supplies a separate analyst-authored tiny workbook with unrelated headers, permuted rows and independently enumerated answers. Include all-positive, all-negative, single row, swapped labels, missing value, duplicate ID and invalid header cases. Require exact fractions or specified errors. Verify both repeatability and sensitivity to changed input, inspect for hard-coding. Protect fixture and expected results separately. The public benchmark is visible and cannot alone rule out memorisation.
- Budget and download identifiers inherit B01. Any unexpected result blocks review. Record discrepancy before changing any proposal. The planner requests a fresh Scientific Evaluator suitability review of B01 and this contract, followed by human sign-off. Neither has occurred.

## Elephant carpaccio order

Each row delivers one observable outcome. Keep each to one session with a recorded demonstration and negative case. Split further if that ceases to be true. Start manually. Gate work uses inert fixtures and separate engineering authorisation. It must not be used to approve itself.

| ID | User-visible outcome | End-to-end evidence required |
|---|---|---|
| PLAN-01 | Evaluator can accept or reject a single frozen B01 dossier | Independent retrieval, source transcription, licence and applicability notes, sealed hashes, decision and reason. Changed bytes invalidate dossier. |
| FREQ-01 | Researcher measures one event from a labelled sheet | Contract above, both B01 runs and independent edge cases. Requires approved dossier and manual isolation. |
| COHORT-01 | Researcher reconciles cohort membership before analysis | B02 exact map and denominator, duplicate or unassigned sample rejected. Narrow A02 check only. |
| STUDY-01 | Reader sees R01 and the prevalence part of R02 together | Compose both skills over the same file and sheet with identical ID selector and no exclusions. Verify shared denominator and hashes, reject mismatched inputs. Report R02 association pending. |
| STUDY-02 | Reader sees four additional complex-event prevalences | Reuse unchanged FREQ-01 with B03 mapping. Compare rounded displays and denominators, reject omitted events. Partial R08. |
| REGIONS-01 | Researcher audits peak categories in an existing call set | B04 exact summary, reject unknown prefix and duplicate region ID. No rediscovery claim. |
| ASSOC-01 | Researcher estimates one HRD/WGD relationship | Blocked until a documented method, independently checked 2×2 fixture and precision rule exist. Require effect and p-value agreement plus invalid margins test. |
| TRANSFER-01 | Researcher repeats FREQ-01 in another cancer cohort | Blocked pending second public pair with independent numerators and denominators. Only mapping may change. Reject a cohort requiring hidden exclusions. |

Proposed first milestone ends at STUDY-01. R03–R12 remain separately scoped. For each publication track planned endpoints, source tier, blocked reasons, verified endpoints over the frozen target set and new versus reused capabilities. Count partial results separately. Release requires CGAS levels 1 and 2, level 3 for combinations, level 4 for study claims and level 5 for cross-context claims.

## Separate engineering track before any chaining

| ID | Demonstration with dummy data | Must reject |
|---|---|---|
| GATE-01 | Stage one approved manifest and read-only input for a mock candidate | Wrong hash, escaped path, attempted protected write or exposure of expected output to candidate |
| GATE-02 | Replay one software check and two independent verdicts to a human eligibility report | Missing log, failed test, malformed verdict, wrong role, stale commit or changed comparator |
| GATE-03 | Resume one interrupted dummy review from the journal without duplicate acceptance | Replayed evidence, exceeded retry/time limit, concurrent or unapproved transition |
| GATE-04 | Independently exercise a single bounded role handoff with inert payload | Untrusted hooks, extra tool access, network egress, another slice or merge attempt |

Independent code review, evaluator evidence and explicit owner approval remain required before any operational use. No automation, status file, runner or release is created by this list.
