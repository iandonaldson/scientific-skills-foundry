# B01-C v0.1 revision 0 · Independent specification review

**FAIL · 2026-12-18 · Scientific Evaluator · PLANNING**

The published aggregate targets remain suitable. The reusable contract leaves the assessed row boundary ambiguous, and the required challenges cannot establish error precedence. Return the [specification](b01-c-specification.md) to the planner for a new revision. Preserve this revision and both earlier verdicts. B01 revision 0 and FREQ-01 remain blocked.

## Review binding

- Reviewed commit `742d5114527eea82fa4ab5a551bcc7ff736332b0`. Line numbers below refer to the committed specification. Line 5 identifies its parent, the planning baseline.
- Committed and working file SHA-256 both matched the handoff value `5ba54cd31bc7ff0ebb96baaf37d7eeb84f4bfb07a65941bbb7f94690daa076f8`. Protected benchmark digest unavailable.
- Fresh, unblinded document review against the [original verdict](b01-evaluation.md), [reconciliation](b01-reconciliation.md) and [B01-C evidence review](b01-c-evaluation.md). No source reacquisition, candidate execution, comparator testing or approval. Examples below are reasoning checks.

```sh
git rev-parse HEAD
git status --short
git log -2 --format='%H %s'
git show HEAD:studies/hgsoc-2025/b01-c-specification.md | shasum -a 256
shasum -a 256 studies/hgsoc-2025/b01-c-specification.md
cat -n studies/hgsoc-2025/b01-c-specification.md
```

## Required changes

1. **Define which cells set the bounds** (lines 41–43, 57–64, 72). Consider a sheet with valid ID, event and notes headers, one complete sample in row 2 and only a note in row 3. Using every occupied cell to determine the last row leads to `ID` in row 3. Ignoring unselected body values for counting and validation can instead produce success with one assessed sample. Specify whether occupancy is computed before ignoring unselected fields, whether an unselected-only interior row is empty, and whether a value beyond the final header extends the header range. Bind each outcome to a challenge. Also specify the first error for a completely blank sheet where there is no last occupied column.
2. **Require competing defects in addition to isolated errors** (lines 50–64, 74). A reader checking all formulas before any labels could satisfy every isolated case while violating row order. Require an earlier unknown label followed by a later selected formula to yield `LABEL`, and an invalid ID with a selected event formula on the same row to yield `FORMULA`. A duplicate header with an absent requested column must yield `HEADER`. Require the exact invalid-input streams and exit 2 in each case.

## Checks that support retention

- **Source and transcription** (lines 9–33). All four object identities, lengths and full hashes agree with the recorded replay evidence. The prior transcription places Chromoplexy first, then HR deficiency and WGD. Both supplementary partitions give 61 + 81 + 104 + 78 = 324, consistent with P Sec3. HRD is 104 + 78 = 182 and WGD is 81 + 78 = 159. The expected overlap 182 × 159 / 324 rounds to 89.3. This corroborates the inferred denominator. Figure 4C does not print it.
- **Mapping** (lines 37–43). The prior inspection supports S alone, Supplementary Data 1, B Sample, D HRDetect and E WholeGenomeDuplication, literal Present and Absent. Rows 2–325 cover 324 distinct sample IDs. The five cohort counts sum to 324. Prior worksheet observations differ from publication by zero for each numerator and denominator. The bounds issue does not change this complete rectangle. Post hoc selection, shared sources and permutation invariance limit the claim to descriptive aggregate agreement. Figure 4B remains unexplained.
- **Comparison** (lines 47–75). Retain strict token types, six fields, exact stream and exit checks, one result per bound case and repetition, and zero tolerance on all four integers. Retain the private hand counts, perturbations, reversed labels, extremes, hidden rows, cached formulas, twice-run requirement and comparator rejection checks. Include valid inline and rich text, Unicode distinctions, and mathematically equivalent decimal or exponent tokens in the private inventory to exercise the decoding and token rules.

## Conditions before adoption

Lines 22 and 79–83 correctly defer operational evidence. Reverify all four raw objects and record publication readings before examining S. Independently check and seal the challenges and answers. Confirm attachment and third-party rights, attribution and software licences. Demonstrate raw-cell fidelity and pin the reader, platform, dependencies, image and comparator. One CPU, 512 MiB RAM, 100 MiB scratch and 60 seconds per proposed unit remain estimates. Measure feasibility and bind total work across both repetitions, comparison, output and expansion limits, enforcement and zero spend.

A human custodian must freeze the complete protected manifest and demonstrate isolation of the candidate from answers, comparator and review evidence. Require fresh review of the revised specification, independent positive review of the frozen manifest and explicit owner approval of that digest, scope and budget. No implementation or automation is authorised.
