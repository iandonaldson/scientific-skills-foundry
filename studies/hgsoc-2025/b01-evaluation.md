# B01 suitability review · 2026-12-17

**BLOCKED** · Independent Scientific Evaluator · Planning only

Both proposed exact numerator checks fail against the public input. Keep B01 v0.1 revision 0 on hold. No implementation was evaluated and no benchmark was approved.

| Event | Article expectation | Workbook Present | Workbook Absent | Difference in positives |
|---|---:|---:|---:|---:|
| HRDetect | 181/324 | 182/324 | 142 | +1 |
| WholeGenomeDuplication | 158/324 | 159/324 | 165 | +1 |

Comparator v1 requires zero difference in both integers for each invocation. Both sources round to 56% and 49% respectively. Those percentages cannot resolve either discrepancy. The two differences do not identify any particular sample or justify an exclusion.

## Source and unit checks

Reviewed commit `ce0d3d78595cff8ef83a3321fdf539211d43063e`. No sealed benchmark digest exists. SHA-256 of the proposed [register](evidence.md) is `ac92bab45820678263ed01269483a4f655cd822a0a6d818e2c5fd6e95d6e9a37` and of the [FREQ-01 proposal](../../documents/feature-list.md) is `7e3d06a78d144324e8c03030b5b32f03f327a868153501c4639c80f3194f4935`.

I transcribed the expectations from [Ewing et al. (2025)](https://doi.org/10.1038/s41467-025-60655-y) before counting workbook labels. In [P](https://pmc.ncbi.nlm.nih.gov/articles/PMC12215056/), Sec3 gives the combined primary tumour cohort size and rounded rates. The Figure 4 caption, panel B, gives the two group sizes and the caption directs readers to Supplementary Data 1. Sec12 links HR deficiency prediction to HRDetect. MOESM2 links S. Its legend describes predicted presence or absence by sample. Whether the figure groups represent precisely the proposed full-sheet counts remains unresolved.

The defensible unit for inspection is a labelled tumour sample. Unique sample strings alone cannot establish patient independence. Use all labelled rows without survival restrictions. Agreement would only check marginal frequencies from processed labels in the same study. It would leave association, upstream calling accuracy, biological validation and transfer untested.

## Reproduction record

Fresh public GETs in an empty temporary directory outside Git succeeded and matched both registered byte lengths and SHA-256 values. Replay acquisition with the following commands.

```sh
base=https://pmc-oa-opendata.s3.amazonaws.com/PMC12215056.1
curl -fsS --max-time 30 --max-filesize 210079 "$base/PMC12215056.1.xml" -o P
curl -fsS --max-time 30 --max-filesize 810539 "$base/41467_2025_60655_MOESM2_ESM.xlsx" -o S
wc -c P S
shasum -a 256 P S
```

| File | Bytes | SHA-256 |
|---|---:|---|
| P | 210079 | `a95112743e7b5415c12aa87162159a4ff20efe4ee2e6afed36bb11fcf9a9bc4d` |
| S | 810539 | `6161c6bec0d926cfc2b192f180b2c72ae13bc6b50aaef8b2af0f0753b4f31078` |

Stop on any mismatch. I used ad hoc `python3` inspection with standard library zipfile, ElementTree and Counter. To reproduce the observations after checking hashes, follow these steps.

1. Read the XML locators above before opening S. Check S with ZipFile.testzip() (no bad member). Resolve `Supplementary Data 1` in xl/workbook.xml via rId2 in xl/_rels/workbook.xml.rels to xl/worksheets/sheet2.xml. The first sheet contains legends.
2. Check cell references in row order against A1:L325. All 3,900 cells were shared strings with no formulas. Decode each value as a zero-based index in xl/sharedStrings.xml, concatenating text nodes within each string without trimming. Verify 12 distinct headers including B Sample, D HRDetect and E WholeGenomeDuplication.
3. Inspect B, D and E separately over rows 2–325. All three had 324 values each with no blanks or surrounding whitespace. B had 324 distinct decoded strings. Count exact labels separately in D and E. Only Present and Absent occurred, with totals above. These observations must remain separate from the article expectations.

P states [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) subject to credit-line exceptions. No separate licence notice surfaced in the workbook shared strings. Retain attribution, DOI, licence link and change disclosure. Confirm attachment and third-party rights before redistribution. This report contains aggregate checks only.

## Conditions to reopen

- The planner should obtain independent primary evidence reconciling the exact figure population and label versions with S, such as a documented inclusion rule or publisher correction. Preserve this failed comparison. Do not substitute workbook counts, relax precision or infer filtering from the differences. Submit any revised pair for fresh review.
- Keep the proposed independent, hand-enumerated challenges including reordered rows, changed inputs, swapped labels, singletons, both extremes, missing labels, duplicate IDs and invalid headers. Also test formula cells with cached values, edge whitespace, unknown labels, blank IDs, interior blank rows and ambiguous selectors. Prove the reader exposes these defects before coercion. Require exit 2 with a specified reason and no result for invalid inputs. No challenges were executed.
- Before approval, resolve software selection, pin the environment and comparator, define the exact schema and errors, verify resource limits and arrange protected custody of expectations and challenge files. Owner sign-off must bind a specific independently reviewed revision and budget.
