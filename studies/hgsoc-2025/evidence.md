# HGSOC public evidence and proposed benchmarks

Scientific Planner · 2026-12-17 · revision 0 · no approvals, scientific runs or reproduction claims

**Start with event prevalence.** The paper supplies exact positive counts separately from the sample labels. This makes a counting error detectable without reconstructing the upstream biology. Use cohort composition as a second check on the population. Neither check validates the authors' calls.

## Download record

[Ewing et al., Nature Communications 16, 5586 (2025)](https://www.nature.com/articles/s41467-025-60655-y) · [PMC full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC12215056/). The publisher page was inaccessible in the web client. Inspected the archived full text, legends, workbook structure, headers and selected rows directly. These public GETs returned the following bytes. Keep files outside version control. Re-fetch in a clean staging area and verify size and SHA-256 before parsing. On mismatch quarantine and request a new revision.

| ID and direct download | Bytes | SHA-256 |
|---|---:|---|
| [P · published article XML](https://pmc-oa-opendata.s3.amazonaws.com/PMC12215056.1/PMC12215056.1.xml) | 210079 | `a95112743e7b5415c12aa87162159a4ff20efe4ee2e6afed36bb11fcf9a9bc4d` |
| [S · Supplementary Data workbook](https://pmc-oa-opendata.s3.amazonaws.com/PMC12215056.1/41467_2025_60655_MOESM2_ESM.xlsx) | 810539 | `6161c6bec0d926cfc2b192f180b2c72ae13bc6b50aaef8b2af0f0753b4f31078` |
| [M · Source Data workbook](https://pmc-oa-opendata.s3.amazonaws.com/PMC12215056.1/41467_2025_60655_MOESM5_ESM.xlsx) | 8928159 | `7285bc42d3122536494b78060d999b37db2fd4f473e92848396104b285b846c7` |

P links both files under Supplementary information. Its licence statement specifies [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) with exceptions for separately credited material. Check each attachment, data source and intended distribution with the owner before packaging. Preserve attribution, DOI, licence and modifications. Default to links and hashes, no redistribution of sample records. Public access does not confer rights to linked controlled data.

S contains a legend and 17 numbered worksheets. `Supplementary Data 1` spans A1:L325. A/B are Cohort/Sample, C–L are Chromoplexy, HRDetect, WholeGenomeDuplication, Tyfonas, SeismicAmplification, ecDNA, BreakageFusionBridges, Chromothripsis, Rigma and Pyrgo. Structural inspection found populated string cells throughout the body, distinct sample string indices and only Present/Absent in event fields. Recheck decoded identifiers independently. No event totals were calculated. M contains Description and Somatic variant calls (A1:LM19330), genes down A, sample IDs across B:LM, sparse semicolon-delimited annotations including multi-event cells. Do not equate empty cells with tested negatives without confirming semantics. M lacks the full call coordinates and per-patient outcomes needed downstream.

## Candidate registry

All entries are proposed v0.1, revision 0. S is the input and P the independently published result file for every row. The IDs above resolve both URLs and both file digests. Expectations are article statements, independent of SSF code but from the same investigators and cohort. They establish intermediate-data agreement only. No alternative cohort or biological truth set is claimed. No reference genome, annotation or randomness required for these summaries. Per pair propose one local CPU, 512 MiB RAM, 100 MiB scratch and 60 s excluding acquisition, unmeasured. Use a pinned streaming workbook reader and standard tabulation, record licences and environment digest before approval. No network during evaluation.

| Pair and capability | Input selector and recipe | Published expectation and comparator v1 |
|---|---|---|
| B01 · F01 descriptive prevalence | S1 B,D, then B,E independently, rows 2–325. One tumour per Sample. Count Present over all assessed samples. | P Results Sec3 and Fig. 4B caption. HRDetect (HRD) 181/324, WholeGenomeDuplication 158/324. Exact integer pairs. Display to nearest whole percent gives published 56% and 49%. |
| B02 · A02 cohort accounting | S1 A:B, unique sample count by literal cohort | P Sec3 opening paragraph. Exact set SHGSOC 115, AOCS 80, BCCA 59, TCGA 44, MDA 26 and total 324. Exclude superscript citation nodes from numbers. |
| B03 · F01 additional events | S1 B with C,J,L,I separately. Same denominator and recipe as B01. | P Results, search “chromoplexy (55%”. Chromoplexy 55%, chromothripsis 40%, pyrgo 28%, BFB 27%. Require denominator 324 and exact rounded percentages, nearest integer half up. Weaker evidence, multiple counts can round alike. |
| B04 · categorical region summary | S8 A1:D45. One row per published focal hotspot. Map Any-AP prefix to amplification and Any-DP to deletion per G2, reject unknowns. | P Results, search “44 focal CNA hotspots”. Exact total 44, deletion 25, amplification 19. Region discovery and boundary accuracy remain untested. |

S1 and S8 mean worksheets named Supplementary Data 1 and Supplementary Data 8. Before approval the evaluator must independently transcribe from P, check figure numbering, inclusion, precision and labels, hash a canonical expected file and comparator, and attest the mapping. Preserve P itself as source. Never infer missing expectations from S, output, or tuning. No comparator or approved fixture exists yet.

## Coverage by CGAS target

Feasibility only. No original-read target is established. “Blocked” means the inspected sources lack a demonstrated complete pair or resolved method. Each narrower claim must retain its scope in reports.

| Target | Publicly testable endpoint | Boundary or missing dependency |
|---|---|---|
| R01 | B02, full published cohort breakdown | Cannot audit upstream enrolment or exclusions. |
| R02 | B01, both marginal prevalences. S1 also supports a contingency table. | P reports OR 0.56 and chi-square p 0.015. Resolve estimator, correction, orientation and rounding before testing association. Do not select settings by fit. |
| R03 | B04, counts by direction | S8 already contains discovered peaks. GISTIC 2.0.23 needs PURPLE segments and separate X handling. |
| R04 | S7 hotspot annotations and S6 expression contrasts can be inspected | CCNE1 enrichment needs breakpoint universe, backgrounds, windows and covariates. Expression contrasts cannot replace these. |
| R05 | S9–10 list CNA/SV candidates, replication, fold changes and adjusted significance | Discovery blocked on matched events, expression, CGC v96 access and filters. |
| R06 | S11 exposes evidence across four callers for listed genes | Cannot rerun selection from filtered hits. Need full mutation universe, annotations and caller inputs. |
| R07 | M supports descriptive gene disruption summaries after token audit | Driver attribution requires functional direction, overlaps, driver universe and denominators. S9–11 lists alone conflate genes and affected samples. |
| R08 | B03 and potentially ecDNA (16% in P), S2 provides amplicon detail | Multiple amplicons per tumour possible. Counting labels cannot verify event detection. |
| R09 | S1 supports binary co-occurrence summaries | Resolve Fig. 4B Fisher wording vs Sec17 logistic regression and script versions. SELECT weighted tests, multiplicity family and regional overlap exclusions need separate specifications. |
| R10 | S13 has aggregate mitochondrial category frequencies | Missing per-sample allele fractions, depth and filtered mtDNA calls for burden and heteroplasmy. |
| R11 | S12 gives Cox summaries for comparison | Need linked survival time, censoring, age, stage, cohort and features for the 277 complete cases in Fig. 6. Do not substitute 324. |
| R12 | S14 gives model results | Need design matrix, preprocessing, folds, seeds, penalty path and selection rule. No refit or predictive validation from coefficients alone. |

P Data availability identifies restricted AOCS EGAD00001000293, BCCA EGAD00001003268, MDA EGAD00001005240 and SHGSOC EGAS00001004410, plus TCGA via GDC. Clinical leads include PCAWG and earlier cohort publications. These leads do not establish an accessible harmonised data join. No access requests or re-identification.

## Code inspection

- [TrajectoriesHGSOC snapshot](https://github.com/EwingGroup/TrajectoriesHGSOC/tree/e4fafc8792d86d850422804941d13f7a8a44b7b9) has an MIT licence and a work-in-progress README citing R 4.1.0. Inspected the tree and selected scripts. Under main_figs, Figure1_A.R expects data/Combined_usable_ids_marker.txt and other local files. Figure1_B_C.R uses longFormatPathogenicOnly.txt.gz and ensemblGenes107.bed. Figure4.R uses SummaryTableSampleCallOfcSV.tsv with different field names and confidence recoding. Figure4_nocomplexOverlaps.R uses regional inputs and binomial models as well as Fisher tests for event pairs. Fig6_survival_inclrevisions.R loads local clinical, mitochondrial and recurrent-event matrices. Those exact inputs were absent from the tree. The published binary labels are the defensible entry point.
- [Earlier processing repository](https://github.com/ailithewing/Structural_variants_BRCA1_2_HRD_inHGSOC/tree/133bea5fe871564d33022e7ad091db799d77ac0a) documents bcbio 1.0.7, stripped paths in Processing/config.sh and a research-only HRDetect pipeline under CodetoPredictHRD. No top-level licence seen. Use as method evidence pending rights review. Neither repository was executed or established as the exact publication environment.
