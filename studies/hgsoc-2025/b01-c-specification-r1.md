# B01-C v0.1 · revision 1 · Figure 4C prevalence

Scientific Planner · 2026-12-18 · PLANNING · **Proposed for independent review, unapproved**

Predecessor [revision 0](b01-c-specification.md) at `742d5114527eea82fa4ab5a551bcc7ff736332b0`, raw Markdown SHA-256 `5ba54cd31bc7ff0ebb96baaf37d7eeb84f4bfb07a65941bbb7f94690daa076f8`.

The [revision 0 review](b01-c-specification-review.md) returned **FAIL**. This proposal defines bounds from all occupied cells and adds required challenges for worksheet structure, competing errors, text decoding and number tokens. The complete study rectangle, reference counts and exact acceptance thresholds remain unchanged. Bind the contract and challenge requirements to revision 1 in every review and manifest.

Can one unchanged counting tool recover both published marginal prevalences from processed tumour labels? This candidate covers only the descriptive part of HGSOC R02, a precursor to CGAS F01. The proposed skill is FREQ-01 `event-prevalence` v0.1, with contract v0.1, literal counting method v1 and exact comparator v1 as specified below. No skill or benchmark release exists.

The planner chose this endpoint **after** the [B01 failure](b01-evaluation.md). Figure 4B and Supplementary Figure 2A report 181 HRD and 158 WGD. The [full-text check](b01-full-text.md) found no documented explanation for the smaller groups. Preserve the [original register](evidence.md), [slice proposal](../../documents/feature-list.md) and failed review. B01 revision 0 and FREQ-01 remain blocked. The [unblinded suitability review](b01-c-evaluation.md) supports drafting this separate claim only.

## Source register and transcription

[Ewing et al. (2025)](https://doi.org/10.1038/s41467-025-60655-y), PMC12215056 version 1. Each link identifies the exact public object. Lengths and SHA-256 values refer to raw files, as recorded in the [reconciliation](b01-reconciliation.md#replay-record) and independently confirmed in the suitability review.

| Object and use | Bytes | SHA-256 |
|---|---:|---|
| [P · article XML, denominator and mapping](https://pmc-oa-opendata.s3.amazonaws.com/PMC12215056.1/PMC12215056.1.xml) | 210079 | `a95112743e7b5415c12aa87162159a4ff20efe4ee2e6afed36bb11fcf9a9bc4d` |
| [F · article PDF, expected numerators](https://pmc-oa-opendata.s3.amazonaws.com/PMC12215056.1/PMC12215056.1.pdf) | 3030023 | `a70b082ddab21338e5a5ce7a9427061f9c770a8ce006a8f08911a06f8d4633a6` |
| [T · supplementary PDF, corroboration](https://pmc-oa-opendata.s3.amazonaws.com/PMC12215056.1/41467_2025_60655_MOESM1_ESM.pdf) | 7098621 | `a9a23bb7ca26cccc5d747ec0ff902c2908996b42da03a7ad5d4391eb1ec41612` |
| [S · MOESM2, sole study input](https://pmc-oa-opendata.s3.amazonaws.com/PMC12215056.1/41467_2025_60655_MOESM2_ESM.xlsx) | 810539 | `6161c6bec0d926cfc2b192f180b2c72ae13bc6b50aaef8b2af0f0753b4f31078` |

Before adoption, the evaluator must verify all four objects outside Git and record the following publication readings **before opening S**. Stop on any discrepancy. Public answers are already visible.

1. Read P Sec3 for 324 primary HGSOC tumours. Check Sec12 for HRDetect as the HR deficiency predictor and the Figure 4 caption for the link to Supplementary Data 1.
2. On F page 6 match both axes of Figure 4C. Interpret diagonal self-overlap as the positive count. The second cell is HR Deficiency and the third Whole Genome Duplication. The first, 181, is Chromoplexy. The caption does not explicitly define the diagonal and panel C lacks its own printed denominator.
3. Independently transcribe T Figure 8A–D (page 9) and Figure 10B (page 11). Each gives neither 61, WGD only 81, HRD only 104 and both 78. They sum to 324. Including both in each marginal gives 104 + 78 and 81 + 78 respectively. The observed joint count 78 and expected overlap 89.3 in F support this reading. Neither is a tool output.

| Invocation | Exact event header | Published positive count | Assessed |
|---|---|---:|---:|
| H | `HRDetect` | 182 | 324 |
| W | `WholeGenomeDuplication` | 159 | 324 |

These are published reference results independent of Foundry code. The figures and worksheet share investigators and cohort. Agreement cannot identify which samples carry either call, establish patient independence, validate upstream predictions, measure association or demonstrate biological replication or transfer. Permuting complete call pairs among sample IDs preserves the aggregates. No held-out claim is possible.

## Input and method v1

The study mapping supplies `--input` S, `--sheet` `Supplementary Data 1`, `--id` `Sample`, `--positive` `Present`, `--negative` `Absent` and `--event` from H or W. Run each separately with identical executable and environment. These selectors belong only in the study recipe.

For source qualification, resolve the named sheet through workbook relationships (rId2, xl/worksheets/sheet2.xml). Confirm A1:L325, 3,900 shared-string cells without formulas, 12 distinct headers in row 1 and complete rows 2–325. Verify B Sample has 324 unique strings, D and E match H and W, and A Cohort totals SHGSOC 115, AOCS 80, BCCA 59, TCGA 44 and MDA 26. Check paired D/E frequencies against T as a mapping check. Keep worksheet observations separate from publication transcription. Never derive or revise expectations from S or candidate output.

### Worksheet bounds and text

For any admissible local XLSX, determine structure on the resolved sheet **before** projecting onto ID and event. This prevents a partially populated record from silently disappearing when the selected fields are missing.

1. An occupied cell has a stored value element, inline string element or formula element, even if the payload is empty, the string decodes to zero characters or the formula has no cache. Count hidden rows and columns. Ignore formatting alone, cell records without any of these elements, row declarations, worksheet dimension hints and cells on other sheets. Never evaluate formulas or use caches in place of literals.
2. With no occupied cells return `HEADER`. Otherwise take the maximum occupied column and maximum occupied row independently across the whole sheet. Require a valid header in row 1 at every column from A through that maximum column. A body value farther right extends this range and any missing header gives `HEADER`. Check the requested names only after all headers pass.
3. With valid and resolved headers, a maximum row of 1 gives `NO_ROWS`. Otherwise inspect every row from 2 through the maximum row inclusive, including gaps. A row with no occupied cell anywhere gives `EMPTY_ROW`. A row occupied only in unselected columns reaches the selected-field checks and gives `ID` because both selected cells are missing. This applies equally at the end and in the interior.
4. After structural checks, ignore unselected body content for field validation and counting. An unselected formula contributes to occupancy only. A complete valid row contributes exactly one observation regardless of the other columns.

Decode literal shared or inline text, preserving whitespace and joining rich text runs in order. Compare Unicode scalar sequences exactly, without trimming, case folding, coercion or normalization. Edge whitespace means a leading or trailing Unicode White_Space character (Unicode 15.1). Reject header and selected formulas before reading cached values.

One row represents one assessed sample. Count rows for `n_assessed` and exact positive matches for `n_positive`. Their ratio is the exact prevalence. No exclusions, missing-value substitution, score thresholding, pooling, weights or rounding. No reference genome, annotation release, seed or random procedure applies.

## Contract v0.1 and comparator v1

Require each of the six named options once with a nonempty value and no edge whitespace. Allow no additional arguments. Require distinct ID and event names and distinct positive and negative labels.

- Success requires exit 0, empty stderr and one UTF-8 JSON object on stdout without BOM, duplicate keys or trailing content except JSON whitespace. Require exactly six fields. Strings `schema_version`, `event`, `positive_label`, `negative_label` must equal `0.1` (string), the selected event and the two supplied labels respectively. Require unsigned base-ten JSON integer tokens for `n_assessed` and `n_positive`, with 1 ≤ assessed and 0 ≤ positive ≤ assessed. Reject booleans, decimal and exponent forms. Object order and insignificant JSON whitespace do not matter.
- Invalid input requires exit 2, empty stdout and exactly the first applicable code below followed by LF on stderr. Apply checks 1–6 globally in order. Then apply checks 7–11 in order within each row, visiting rows in increasing worksheet row number. Stop at the first failing row and its first applicable check. A later body defect can never supersede an earlier row failure. An operational failure such as a read permission error requires exit 1, empty stdout and `EXECUTION_ERROR` followed by LF. It cannot satisfy a scientific case. Never expose sample identifiers in results or diagnostics.

| Order | Condition | Code |
|---|---|---|
| 1 | Invalid arguments, including equal selectors or equal labels | `ARGUMENT` |
| 2 | Malformed XLSX or invalid cell references | `WORKBOOK` |
| 3 | Sheet name fails to resolve uniquely | `SHEET` |
| 4 | Blank sheet or any header missing, empty, nonliteral text, formula, edge whitespace or duplicate | `HEADER` |
| 5 | Either selected header absent | `COLUMN` |
| 6 | Valid headers without observations | `NO_ROWS` |
| 7 | No occupied cell in this body row | `EMPTY_ROW` |
| 8 | Either selected cell contains a formula | `FORMULA` |
| 9 | Missing, empty, nontext or edge-whitespace ID | `ID` |
| 10 | ID already seen | `DUPLICATE_ID` |
| 11 | Missing, empty or nontext event, edge whitespace or unknown label | `LABEL` |

The trusted comparator first verifies manifest and run bindings. Match cases by approved invocation ID. Require one result per scheduled case and repetition, with no extras. Validate streams and exit status, then compare decoded strings and integers with the sealed case record. For H and W require observed minus published equal to **zero for each of four integers**. Reject even proportional counts or matching displayed percentages. Require every challenge and repeat to pass. Record expected, observed, differences and decision per check. A mismatch fails the check. Missing or untrusted evidence, resource breaches and unexplained failures block progression. Preserve failed evidence and stop without automatic retry.

## Independent challenges required before approval

A separate analyst must author small, unrelated workbooks and hand-enumerate exact expected counts or errors before candidate access. The evaluator independently checks each answer and seals the case inventory. Keep private values and files out of this repository. Require separate cases for each condition below.

- Use unrelated sheet, headers and labels, reordered columns and a mixed, asymmetric positive fraction. Permute rows without changing the result. Reverse label arguments to require the complementary count. Change one negative to positive to require exactly one additional positive at fixed denominator. Include a second event with a different total, an irrelevant column and a hidden assessed row.
- Include positive and negative singletons, multiple all-positive and all-negative rows. Require exact full objects. Run every study and challenge invocation twice in clean processes and require identical decoded outcomes.
- Isolate every invalid-input code. Include duplicate and blank headers, absent and identical selectors, identical labels, unknown sheet, empty body, interior blank row, blank and duplicate IDs, numeric IDs, missing, numeric, unknown and wrong-case labels, leading and trailing whitespace in each selected field, and formulas with plausible cached text in each selected column and header. Verify raw cell types and defects survive reader inspection before conversion.
- Independently challenge the comparator with wrong denominators, swapped events, malformed output, extra fields, duplicate keys, wrong error streams, missing runs and stale hashes. Require rejection in each case. Review source for hard-coded answers and study assumptions. Public agreement alone is insufficient.

### Mandatory boundary and precedence cases

Require each row below as a separate private case in addition to the isolated checks. Unless specified, use valid options and a valid worksheet with ID, event and notes headers in A1:C1, a complete positive singleton in row 2 and no other data. A note means a stored text value in column C. Any added complete row has a fresh ID. For **each** error require exit 2, zero stdout bytes and stderr consisting solely of the listed ASCII code and one LF. For success require the complete success contract and the stated positive and assessed counts.

| Change | Required result |
|---|---|
| Remove every occupied cell | `HEADER` |
| Leave formatting alone on an otherwise blank sheet | `HEADER` |
| Remove row 1 while retaining the sample | `HEADER` |
| Keep only valid headers and trailing formatting | `NO_ROWS` |
| Add formatting alone below and to the right of the data and extend the dimension hint | Success 1/1 |
| Add only a note in row 3 | `ID` |
| Add only a note in row 3 followed by a complete row 4 | `ID` |
| Leave row 3 entirely unoccupied before a complete row 4 | `EMPTY_ROW` |
| Add a value in D2 with D1 absent | `HEADER` |
| Add an unselected formula in C2 | Success 1/1 |
| Add only an uncached formula in C3 | `ID` |
| Add only an explicitly stored empty inline string in C3 | `ID` |
| Give row 2 an unknown event label and row 3 a valid ID and event formula | `LABEL` |
| Give row 2 a numeric ID and event formula | `FORMULA` |
| Replace the event header with a duplicate of the ID header, keeping the event selector unchanged | `HEADER` |
| Request an absent column with valid headers and no body | `COLUMN` |
| Give row 2 a numeric ID and unknown label | `ID` |
| Repeat the row 2 ID in row 3 with an unknown label | `DUPLICATE_ID` |

### Mandatory text and comparator cases

- Require valid inline text and multi-run rich text in both shared and inline strings. Split headers, IDs and labels across runs, including internal whitespace at a run boundary. Require the same full success object as for equivalent plain text. A repeated ID encoded differently but decoding to identical scalars must yield `DUPLICATE_ID`.
- Require distinct IDs differing only by composed versus decomposed Unicode spelling to count separately. Require a canonically equivalent but scalar-distinct event spelling outside both supplied labels to yield `LABEL`, and the analogous header mismatch to yield `COLUMN`. Exercise leading and trailing U+00A0 in separate header, ID and event cases for `HEADER`, `ID` and `LABEL` respectively. Apply the same exact error protocol and two repetitions to all cases.
- For each integer field independently, replace a correct nonzero count in an otherwise valid success stream with a mathematically equal decimal token and, separately, an equal exponent token. Require rejection of all four mutations. Include a valid integer control and a Boolean substitution for a count of one. Require acceptance of the control and rejection of the Boolean.

## Approval gates and custody

1. **Rights and environment.** P specifies [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) subject to credit exceptions. Retain authorship, DOI, licence and change notices. Owner must confirm attachment and third-party rights for intended storage and use before adoption. Keep datasets, private fixtures, logs and outputs outside public Git. No controlled data. Compare established readers including R readxl with base tabulation against the raw-cell requirements. Reject readers that silently coerce or hide defects unless independently checked before ingestion. Software choice and rights remain open. Record exact Linux platform, reader, runtime, dependencies, licences, lockfile, image and comparator versions and digests before approval.
2. **Proposed zero-spend limits.** Estimate one local CPU, 512 MiB RAM, 100 MiB scratch and 60 seconds wall time for H and W together per repetition, excluding acquisition. Apply the same ceilings to each challenge repetition including comparison. Use serial execution, no workload network and no paid services. These estimates are unmeasured. Before approval verify feasibility and bind total case count, total time, output and archive expansion limits and external enforcement in the budget. Stop for credentials, expenditure, new infrastructure or any overrun.
3. **Protected snapshot.** A human custodian must freeze the specification path, Git commit and raw SHA-256, source objects and locators, signed transcription, canonical expected records, challenge inputs and answers, comparator, contract, software pins, budget and rights evidence. Record immutable URIs, byte lengths and SHA-256 for each artifact in a separately protected manifest. Private expectation URIs and hashes, comparator artifact and manifest digest are **pending**. Publication hashes above bind the source evidence only. Require read-only inputs, isolated writable scratch and bounded output. Stop the candidate before a separate trusted comparator receives outputs and sealed answers. Deny candidate access to expectations, comparator, journal and review evidence.
4. **Review and decision.** Request a fresh Scientific Evaluator assessment of this revision, then require a positive independent verdict covering the complete frozen manifest before explicit owner approval of its digest, scope and budget. Record reviewer identity, date, revision, commit, digests, checks, evidence locations, findings and pass/fail/blocked status in protected history. Owner records decision and date against the same identifiers. Changes require a new freeze, review and approval. No implementation authority follows from this proposal.
5. **Later evidence.** Only after separate authorization, bind each run to candidate commit and executable digest, environment, manifest, case, attempt, input hash, full command and selectors, timestamps, resource use, exit, stream hashes and comparator findings. Retain role-separated evidence with immutable paths and hashes. Require fresh independent code and scientific reviews of the same candidate. Changed code invalidates both. No automatic transitions, merge or release.
