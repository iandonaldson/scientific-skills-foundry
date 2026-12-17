# B01-C suitability review · 2026-12-17

Scientific Evaluator · PLANNING · baseline `391c9a5d1600f432a6453cef318df93e9c3d4a4f`
[Proposal](b01-reconciliation.md) SHA-256 `bf33ffe155bfe0c1e603d106fc65833045e07572d24b14380d86307647c8f868`. No approved benchmark digest exists.

**PASS for evidential suitability only.** The two published Figure 4C marginal counts support an exact descriptive check of processed tumour labels. A separate versioned proposal can proceed to preparation. [B01 revision 0](b01-evaluation.md) and FREQ-01 remain blocked. No benchmark approval, implementation or candidate testing follows from this verdict.

## Publication evidence recorded before counting

The required handoff already disclosed the proposed results. In a fresh session I independently retrieved the sources and recorded the following readings before decoding the worksheet. This review was unblinded.

- [Ewing et al., Figure 4C, p. 6](https://pmc-oa-opendata.s3.amazonaws.com/PMC12215056.1/PMC12215056.1.pdf#page=6). Matching row and column labels gives the grey diagonal in order — Chromoplexy 181, HR Deficiency 182, Whole Genome Duplication 159, Tyfonas 7, Seismic Amplification 19, ecDNA 52, BFB 86, Chromothripsis 128, Rigma 62 and Pyrgo 92. A feature co-occurring with itself counts its positive samples. The caption describes observed and expected overlaps without explicitly defining the diagonal. The HRD–WGD cell shows 78 over 89.3. The latter agrees with 182 × 159 / 324 = 89.3148 rounded to one decimal under independence.
- [Supplementary information](https://pmc-oa-opendata.s3.amazonaws.com/PMC12215056.1/41467_2025_60655_MOESM1_ESM.pdf). Figure 8A–D on p. 9 gives neither 61, WGD only 81, HRD only 104 and both 78. Figure 10B on p. 11 gives both 78, HRD only 104, WGD only 81 and neither 61. Each partition totals 324 and independently of the worksheet yields HRD 104 + 78 = 182 and WGD 81 + 78 = 159. Each exclusive group excludes the other event. Each marginal includes both-positive tumours.
- [Article XML](https://pmc-oa-opendata.s3.amazonaws.com/PMC12215056.1/PMC12215056.1.xml) Sec3 identifies 324 primary HGSOC tumours. The partitions and expected overlap support using this denominator for panel C, which does not print its own N. Sec12 links HRDetect to tumour HR deficiency prediction. The Figure 4 caption directs readers to Supplementary Data 1 for HRD and WGD. Use the published binary calls without deriving a score threshold.

## Independent worksheet observations

[Supplementary Data 1](https://pmc-oa-opendata.s3.amazonaws.com/PMC12215056.1/41467_2025_60655_MOESM2_ESM.xlsx) contains 324 distinct nonblank B Sample strings. A Cohort matches Sec3 by group — SHGSOC 115, AOCS 80, BCCA 59, TCGA 44 and MDA 26. No filters or imputation. Both event columns contain only the two literal labels below.

| Worksheet field | Present | Absent | Publication target | Observed minus target (positive, total) |
|---|---:|---:|---:|---:|
| D HRDetect | 182 | 142 | 182/324 | 0, 0 |
| E WholeGenomeDuplication | 159 | 165 | 159/324 | 0, 0 |

All four integer differences meet the proposed zero tolerance. Paired D/E rows give 61 neither, 81 WGD only, 104 HRD only and 78 both. C Chromoplexy gives 181 positives. These auxiliary observations check interpretation only. Even exact joint counts cannot identify which samples carried each label. Permuting complete label pairs among IDs would preserve every aggregate above.

Figure 4B and Supplementary Figure 2A (p. 3) still give 181 HRD and 158 WGD, one fewer each. No basis to infer a common missing tumour, a corrected caption or an exclusion. The planner selected B01-C after the original discrepancy. The published targets predate Foundry and can be transcribed without its implementation, but all presentations share the study and may share underlying calls. Limit claims to aggregate agreement. This cannot establish held-out performance, association, upstream accuracy or biological replication.

## Replay and conditions

In a fresh temporary directory outside Git, retrieve each linked file with `curl -fsSO` using the PDF URL without its page fragment. Run `wc -c *` and `shasum -a 256 *`. All four downloads matched the [baseline byte counts and full digests](b01-reconciliation.md#replay-record). Stop on any mismatch.

1. Inspect XML Sec3 and Sec12 with Python ElementTree. Render article p. 6 with `pdftoppm -f 6 -l 6 -singlefile -scale-to 5000 -x 315 -y 1180 -W 1200 -H 865 -png PMC12215056.1.pdf c`. Check the full page for the caption. Run `pdftotext -layout` on supplement pages 3, 9 and 11. Record the labelled values before inspecting S.
2. With Python zipfile, ElementTree and Counter, verify ZIP integrity (no bad member), resolve the named sheet via rId2 to worksheets/sheet2.xml and check A1:L325 in row order (3,900 shared strings, no formulas). Concatenate descendant text nodes named t in each shared string, index from zero and preserve whitespace. Check headers and count rows 2–325 by literal column values and paired D/E. A–E had no blanks or surrounding whitespace.
3. Before adoption retain the [independent challenges and reader requirements](b01-evaluation.md#conditions-to-reopen), including altered inputs to detect fixed public answers. Freeze the schema, errors, exact comparator, pinned environment, protected evidence and challenges. Resolve attachment rights, resource limits and budget. Require independent review of that revision and explicit owner approval. Keep the failed pair separate throughout.
