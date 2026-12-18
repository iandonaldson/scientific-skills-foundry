# B01-C v0.1 revision 1 · Independent specification review

**PASS for the specification only · 2026-12-18 · Scientific Evaluator · PLANNING**

[Revision 1](b01-c-specification-r1.md) resolves both [revision 0 findings](b01-c-specification-review.md) and preserves the exact aggregate comparison. The protected benchmark remains unapproved. [B01 revision 0](b01-evaluation.md) and FREQ-01 remain blocked.

## Review binding

Reviewed commit `1e81422900cc476e6ec5f660dd17f649cfaaebb0`. Committed and working Markdown both yielded SHA-256 `782c15c7dfac8ab0c02a3d5b07b596c4989f79bdeffe3ec51301c14d356abc62`. The [handoff at that commit](../../documents/progress.md) supplied only the predecessor digest. I verified that digest against the predecessor commit and computed the revision 1 digest directly. No protected manifest digest exists.

Fresh, unblinded document review. I compared the revisions, checked the recorded evidence and worked through the required cases by inspection. No source reacquisition, implementation, candidate or comparator execution, or benchmark approval occurred.

```sh
git status -sb
git rev-parse HEAD
cd studies/hgsoc-2025
git show 1e814229:./b01-c-specification-r1.md | shasum -a 256
git show 742d5114527eea82fa4ab5a551bcc7ff736332b0:studies/hgsoc-2025/b01-c-specification.md | shasum -a 256
shasum -a 256 b01-c-specification*.md
diff -u b01-c-specification{,-r1}.md
```

## Findings

1. **Worksheet bounds resolved.** Occupancy on the resolved sheet precedes field selection. A trailing or interior notes-only row reaches `ID`. An unoccupied interior row yields `EMPTY_ROW`. A value in D2 without D1 invalidates the header. A blank or formatting-only sheet yields `HEADER`, while valid resolved headers alone yield `NO_ROWS`. Formatting and dimension hints cannot extend the range. An unselected formula in C2 preserves the singleton 1/1. An uncached formula or stored empty inline string alone in C3 extends the range and yields `ID`. The mandatory cases distinguish these outcomes.
2. **Error precedence resolved.** Duplicate headers mask an absent selector (`HEADER`), and a missing requested column precedes an empty body (`COLUMN`). An unknown label before a later formula gives `LABEL`. A numeric ID alongside a formula gives `FORMULA`. With an unknown label, a numeric ID gives `ID` and a repeated ID gives `DUPLICATE_ID`. Each requires exit 2, empty stdout and only the code followed by LF on stderr. These cases distinguish global checks, row order and priority within a row.

## Scientific and comparator checks

All four object identities, lengths and digests agree with the [replay record](b01-reconciliation.md#replay-record) and [prior evidence review](b01-c-evaluation.md). Figure 4C's first diagonal value belongs to Chromoplexy. The next two agree with both supplementary partitions. HRD is 104 + 78 = 182 and WGD is 81 + 78 = 159. The denominator inferred from Sec3 and 61 + 81 + 104 + 78 = 324 also gives expected overlap 182 × 159 / 324 ≈ 89.3.

The five cohort totals sum to 324. Prior observations on S, Supplementary Data 1, rows 2–325 with distinct B Sample IDs and literal Present/Absent calls in D HRDetect and E WholeGenomeDuplication, give differences of zero for both numerators and both denominators. Each integer must match exactly. Post hoc selection, shared sources and invariance to label-pair permutation limit inference to descriptive aggregate agreement. The [Figure 4B discrepancy](b01-full-text.md) remains unexplained.

Retain the six-field contract, exact streams, case and repetition bindings, two clean runs, private hand counts, altered labels and inputs, raw-cell challenges and comparator rejection controls. Rich text and scalar distinctions exercise decoding. Decimal and exponent substitutions in each count plus the Boolean mutation check token type even when numeric values compare equal.

## Outstanding conditions

Before adoption, reverify all four objects and record publication readings before inspecting S. Independently check and seal the private inventory and answers. Confirm attachment and third-party rights, attribution and software licences. Demonstrate reader fidelity and pin the platform, reader, dependencies, image and comparator. The proposed one CPU, 512 MiB RAM, 100 MiB scratch and 60 seconds per specified unit remain unmeasured. Verify feasibility and bind total work, both repetitions, comparison, output and expansion limits, enforcement and zero spend.

A human custodian must freeze the complete protected manifest and demonstrate isolation from answers, comparator and review evidence. Require independent positive review of that manifest and explicit owner approval of the same digest, scope and budget. This verdict grants no implementation or automation authority.
