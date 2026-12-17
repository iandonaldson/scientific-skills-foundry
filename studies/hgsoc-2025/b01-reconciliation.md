# B01 evidence reconciliation · 2026-12-17

Scientific Planner · PLANNING · reviewed repository baseline `db8d92adc7d106a860a10a08459f82ed29789253`

**B01 revision 0 remains blocked.** [Ewing et al. (2025)](https://www.nature.com/articles/s41467-025-60655-y) publish two sets of counts. Figure 4C and two supplementary figures support the workbook totals. Figure 4B and Supplementary Figure 2 give smaller groups. The evidence resolves which published numbers agree with the full worksheet. It leaves the reason for the difference open. Preserve the [register](evidence.md), [failed comparison](b01-evaluation.md) and [FREQ-01 proposal](../../documents/feature-list.md) unchanged.

## Primary evidence

| Source | HRD | WGD | What the numbers describe |
|---|---:|---:|---|
| Figure 4B caption, article p. 6 | 181 | 158 | Groups used to describe enrichment. The 324 denominator in B01 comes from Results Sec3. The caption does not give a panel-specific denominator. |
| Supplementary Figure 2A caption, supplement p. 3 | 181 | 158 | Groups in the copy-number hotspot analysis. |
| Figure 4C graphic, article p. 6 | 182 | 159 | Grey diagonal cells for HR Deficiency and Whole Genome Duplication. The first diagonal cell, 181, belongs to Chromoplexy. |
| Supplementary Figures 8A–D and 10B captions, supplement pp. 9 and 11 | 182 | 159 | Derived separately from each printed four-way partition below. |
| Supplementary Data 1, all 324 sample rows | 182 | 159 | Observed counts of Present, consistent with the evaluator's inspection. |

Both supplementary captions give 61 neither, 81 WGD only, 104 HRD only and 78 both. These groups total 324. Adding the shared group gives 104 + 78 = 182 HRD and 81 + 78 = 159 WGD. Figure 4C also prints 78 above 89.3 in the HRD–WGD cell, distinguishing observed overlap from expected overlap. I independently tallied the four literal D/E combinations in S and obtained the same four counts. This checks aggregate consistency only. The figures do not identify individual samples. These sources share investigators and cohort.

### Why the smaller groups remain unresolved

- In the [author snapshot](https://github.com/EwingGroup/TrajectoriesHGSOC/tree/e4fafc8792d86d850422804941d13f7a8a44b7b9), [Figure4_nocomplexOverlaps.R lines 5–36](https://github.com/EwingGroup/TrajectoriesHGSOC/blob/e4fafc8792d86d850422804941d13f7a8a44b7b9/main_figs/Figure4_nocomplexOverlaps.R#L5-L36) uses sample names from SuppTable1.txt. It appends HRDetectStat and WholeGenomeDuplication by position after binary recoding. Regional overlap handling concerns complex events. The fraction-of-genome merge feeds a separate plot. The [enrichment models](https://github.com/EwingGroup/TrajectoriesHGSOC/blob/e4fafc8792d86d850422804941d13f7a8a44b7b9/main_figs/Figure4_nocomplexOverlaps.R#L104-L145) use the original combined matrix without an explicit sample subset. Their script comment calls this panel 4C, while the published enrichment plot is 4B.
- [Figure4.R](https://github.com/EwingGroup/TrajectoriesHGSOC/blob/e4fafc8792d86d850422804941d13f7a8a44b7b9/main_figs/Figure4.R) reads SummaryTableSampleCallOfcSV.tsv. Its totals greater than two filter applies to an exploratory heatmap. Neither named input appears in the recursive snapshot tree. Neither script establishes the final panel inputs, model-specific missingness or an exclusion explaining both counts. Scripts were inspected only.
- Searches for author and publisher corrections by article title and DOI, P's related-article elements and [Crossref metadata](https://api.crossref.org/works/10.1038/s41467-025-60655-y) identified no correction explaining these counts. An additional Europe PMC API request returned HTTP 503. This search cannot establish absence of a correction.

No basis was found to remove a sample, change a label, assume a caption error or accept rounded percentages. Reopen B01 only with a documented link between the actual Figure 4B population, label version and worksheet, or an applicable formal correction, followed by independent review and owner approval.

## B01-C · separate candidate for review only

Propose a descriptive check of the published Figure 4C marginals. This candidate was identified after seeing the failed comparison. Its expectations are printed independently of any Foundry implementation. It is neither blinded nor a repair of B01.

- **Input** — S, worksheet Supplementary Data 1, header row 1, rows 2–325 inclusive. Use B Sample with D HRDetect and separately B Sample with E WholeGenomeDuplication. Count exact Present over all assessed tumour samples. Accept only Present or Absent, require unique nonblank IDs and complete values. No filters. P Sec12 supports the HRDetect mapping.
- **Expected** — transcribe the second and third diagonal cells of Figure 4C as numerators and use P Sec3 combined cohort size as denominator, corroborated by the supplementary partitions. HRDetect **182/324**, WholeGenomeDuplication **159/324**. Apply comparator v1 with zero integer differences on both pairs. No rounded fallback. Scope excludes Figure 4B, association tests, sample-level concordance and upstream biological accuracy.
- **Gate** — a fresh Scientific Evaluator should independently read the figure and captions before inspecting S, challenge the diagonal interpretation and denominator, and review the mapping and post hoc selection. Retain all [challenge and custody requirements](b01-evaluation.md#conditions-to-reopen). Resolve reader, contract, comparator, licences, resource limits and protected manifest before owner approval of a specific revision and budget. No registration change, approval, implementation or scientific test run follows from this report.

## Replay record

Fresh public downloads outside Git. Verify raw sizes and SHA-256 before inspection. P and S matched the [registered downloads](evidence.md#download-record). The two additional files come from the same PMC article version.

| File | Bytes | SHA-256 |
|---|---:|---|
| P, article XML | 210079 | `a95112743e7b5415c12aa87162159a4ff20efe4ee2e6afed36bb11fcf9a9bc4d` |
| S, workbook | 810539 | `6161c6bec0d926cfc2b192f180b2c72ae13bc6b50aaef8b2af0f0753b4f31078` |
| [Article PDF](https://pmc-oa-opendata.s3.amazonaws.com/PMC12215056.1/PMC12215056.1.pdf) | 3030023 | `a70b082ddab21338e5a5ce7a9427061f9c770a8ce006a8f08911a06f8d4633a6` |
| [Supplementary information PDF](https://pmc-oa-opendata.s3.amazonaws.com/PMC12215056.1/41467_2025_60655_MOESM1_ESM.pdf) | 7098621 | `a9a23bb7ca26cccc5d747ec0ff902c2908996b42da03a7ad5d4391eb1ec41612` |

Render article page 6 with Poppler pdftoppm at scale-to 5000 and inspect the upper left of panel C against both axes. Read panel B in the caption below. Search the supplement with pdftotext -layout for N=181 and N=78 and check the full captions. For S follow the [shared-string decoding steps](b01-evaluation.md#reproduction-record) and tally paired D/E values without recoding. Keep public aggregates separate from data files and protected expectations.
