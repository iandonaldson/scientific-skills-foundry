# Cancer Genome Analysis Skills (CGAS)

**Version:** 0.1 — Draft for collaborative review

## 1. Problem

Cancer genome analysis involves numerous established computational applications, statistical methods and data transformations. Although individual applications are often well documented, the knowledge required to combine them into scientifically valid workflows remains fragmented across publications, repositories and individual researchers.

Reproducing published studies frequently requires substantial manual intervention, including:

- Identifying and acquiring appropriate datasets.

- Discovering and installing software dependencies.

- Understanding application-specific input and output formats.

- Reconstructing undocumented data transformations.

- Selecting appropriate parameters and statistical methods.

- Establishing whether computational results are scientifically correct.

Agentic AI systems offer an opportunity to encapsulate this knowledge in reusable SKILLs. However, the usefulness of such SKILLs depends on their scientific validity, reproducibility, composability and independent verification.

This project will establish a library of independently verifiable SKILLs for cancer genome analysis, using a published study as the initial source of requirements and as an integration-level acceptance test.

## 2. Product vision

A computational scientist or AI agent should be able to construct and execute a cancer genome analysis workflow by discovering and combining existing SKILLs, without having to reconstruct the underlying analytical methodology for every new study.

Each SKILL shall encapsulate:

- A clearly defined scientific capability.

- The knowledge required to apply that capability.

- Explicit input and output contracts.

- References to existing computational applications.

- Executable software where required.

- Independently established benchmark input and result datasets.

- Automated scientific verification procedures.

- Limitations and conditions of applicability.

Study-specific meta-SKILLs shall combine reusable SKILLs into larger analytical workflows.

The long-term value of the product shall reside in the reusable library, rather than in any individual study reproduction.

## 3. Users

### Computational scientists and bioinformaticians

Users wishing to:

- Apply established analytical methods to new cancer datasets.

- Reproduce published scientific findings.

- Integrate genomic, transcriptomic and clinical data.

- Discover appropriate computational methods for a scientific question.

- Construct reproducible workflows without developing every component from scratch.

### Scientific AI agents

Agents wishing to:

- Discover capabilities relevant to a scientific objective.

- Determine whether available data satisfy a SKILL's requirements.

- Execute established analytical recipes.

- Validate intermediate and final results.

- Combine independently verified capabilities into new workflows.

- Identify missing data, capabilities and methodological limitations.

### Software development agents

Agents responsible for developing, testing and extending the library using the coding harness.

## 4. Reference study

The initial reference study shall be:

Ewing et al. (2025). *Divergent trajectories to structural diversity impact patient survival in high grade serous ovarian cancer*. Nature Communications 16, 5586.

DOI: 10.1038/s41467-025-60655-y

Publication:\
[https://www.nature.com/articles/s41467-025-60655-y](https://www.nature.com/articles/s41467-025-60655-y)

Analysis code:\
[https://github.com/EwingGroup/TrajectoriesHGSOC](https://github.com/EwingGroup/TrajectoriesHGSOC)

Primary processing code:\
[https://github.com/ailithewing/Structural_variants_BRCA1_2_HRD_inHGSOC](https://github.com/ailithewing/Structural_variants_BRCA1_2_HRD_inHGSOC)

The study shall be used to:

1. Identify required scientific capabilities.

2. Identify existing tools and analytical methods.

3. Identify suitable data contracts.

4. Establish candidate benchmark datasets.

5. Define scientific integration tests.

6. Demonstrate the composition of reusable SKILLs into a study-specific meta-SKILL.

Reproducing the reference study is a validation objective, not a restriction on the applicability of the product.

## 5. Scope

### In scope

Version 1 shall encompass:

- Cancer genomic data acquisition and harmonisation.

- Somatic and germline variant analysis.

- Structural variation and copy-number analysis.

- Genomic instability and mutational signature analysis.

- Bulk RNA-seq quantification and differential expression.

- Identification of recurrent genomic alterations.

- Candidate cancer driver identification.

- Integration of genomic and transcriptomic data.

- Mitochondrial genome analysis.

- Statistical analysis of genomic event co-occurrence.

- Integration of molecular and clinical data.

- Survival analysis and prognostic feature selection.

- Reproducible scientific reporting.

- Composition of SKILLs into study-specific meta-SKILLs.

- Automated scientific verification.

### Out of scope

- Development of replacements for established scientific algorithms without demonstrated need.

- Clinical diagnostic or treatment recommendation systems.

- Acquisition of controlled-access datasets without authorisation.

- Mandatory cloud infrastructure.

- Graphical user interfaces.

- Training foundation models.

- Autonomous generation of unverified scientific conclusions.

- Reproduction of results for which the necessary original input data are unavailable.

## 6. Product principles

### 6.1 Generality

A reusable SKILL must not contain hard-coded assumptions specific to the HGSOC study.

Cohort identifiers, genes of interest, disease types, reference genome versions, analysis thresholds and covariates shall be supplied through explicit inputs or configuration.

Disease-specific logic belongs in meta-SKILLs or study configurations.

### 6.2 Composability

Outputs from one SKILL shall be usable as inputs to other compatible SKILLs.

SKILLs shall communicate through documented, versioned data contracts.

A SKILL shall not depend on implicit conversational state, undocumented filesystem locations or the identity of the agent executing it.

### 6.3 Reuse before implementation

Existing computational applications and SKILLs shall be preferred where suitable.

The development agent shall investigate existing:

- Agent SKILLs.

- Command-line applications.

- Scientific libraries.

- Workflow modules.

- Reference implementations.

- Benchmark datasets.

New software shall be created only where existing software cannot adequately satisfy the required capability or interface.

### 6.4 Separation of knowledge and execution

A SKILL describes how to perform a scientific task.

A computational tool performs the underlying operation.

Numerical and statistical results shall be generated by executable software, not by an LLM's unaided reasoning.

### 6.5 Verification before implementation

Every released SKILL shall have at least one independently established benchmark input/result pair.

A development agent must establish the expected result and acceptance criteria before implementing the capability.

A SKILL without an accessible and suitable benchmark shall remain unverified.

### 6.6 Scientific transparency

All results shall retain provenance, including input versions, reference data, software versions, parameters, random seeds where applicable and execution history.

The product shall distinguish computational reproducibility from independent biological validation.

## 7. Definition of a SKILL

A SKILL is a documented, reusable recipe for accomplishing a scientific or data-processing task using one or more underlying computational applications.

A SKILL shall specify:

- Name and scientific purpose.

- When it should and should not be used.

- Required and optional inputs.

- Input data contracts.

- Required computational applications.

- Method selection and parameterisation.

- Execution procedure.

- Expected outputs and output data contracts.

- Quality-control procedures.

- Scientific interpretation and limitations.

- Benchmark datasets.

- Verification procedure.

- References.

The proposed implementation shall follow the open Agent Skills specification:

[https://agentskills.io/](https://agentskills.io/)

Each SKILL shall have a machine-readable identity and version.

Each SKILL shall be executable or testable independently of an AI agent.

Where a suitable external SKILL already exists, the product may reference it rather than duplicate it, subject to compatibility and verification requirements.

## 8. Proposed SKILL catalogue

The following catalogue describes logical scientific capabilities. It is not yet a feature-slice list.

Each capability may be implemented incrementally through multiple vertical slices.

### Group A — Data acquisition and harmonisation

| ID  | SKILL                         | Inputs → outputs                                     | Candidate tools                       |
| --- | ----------------------------- | ---------------------------------------------------- | ------------------------------------- |
| A01 | acquire-dataset               | Dataset accession/manifest → verified local files    | GDC client, ENA, GEO, HTTP clients    |
| A02 | harmonise-cohort              | Sample metadata → canonical cohort manifest          | Custom CLI                            |
| A03 | prepare-reference-genome      | Reference accession → indexed reference bundle       | samtools, BWA, GATK                   |
| A04 | harmonise-genomic-coordinates | Genomic intervals and build → target-build intervals | liftOver, CrossMap                    |
| A05 | validate-genomic-data         | Genomic files and manifest → validation report       | bcftools, samtools, schema validators |

### Group B — Primary genomic processing

| ID  | SKILL                                 | Inputs → outputs                                                 | Candidate tools                     |
| --- | ------------------------------------- | ---------------------------------------------------------------- | ----------------------------------- |
| B01 | align-dna-reads                       | FASTQ → aligned BAM/CRAM                                         | BWA-MEM or equivalent               |
| B02 | assess-sample-identity                | Tumour/normal alignments → identity concordance                  | Qsignature                          |
| B03 | estimate-contamination                | Alignments → contamination estimates                             | VerifyBamID                         |
| B04 | call-germline-variants                | Normal BAM/CRAM → germline VCF                                   | GATK HaplotypeCaller                |
| B05 | call-somatic-small-variants           | Tumour/normal BAM → somatic VCF                                  | Mutect2, Strelka2, VarDict          |
| B06 | reconcile-small-variant-calls         | Multiple VCFs → consensus VCF                                    | bcftools, custom reconciliation     |
| B07 | call-structural-variants              | Tumour/normal BAM → SV calls                                     | Manta, GRIDSS                       |
| B08 | reconcile-structural-variant-calls    | Multiple SV callsets → consensus SVs                             | viola-sv                            |
| B09 | estimate-copy-number                  | Tumour/normal alignments → CNA segments                          | CNVkit, CLImAT, PURPLE              |
| B10 | reconcile-copy-number-calls           | CNA callsets → consensus segments                                | Reference implementation/custom CLI |
| B11 | annotate-variants                     | Variant calls → consequence annotations                          | Ensembl VEP                         |
| B12 | identify-pathogenic-germline-variants | Annotated germline variants and gene set → pathogenic candidates | ClinVar, annotation tools           |

### Group C — Transcriptomic analysis

| ID  | SKILL                          | Inputs → outputs                                                 | Candidate tools          |
| --- | ------------------------------ | ---------------------------------------------------------------- | ------------------------ |
| C01 | quantify-transcript-expression | RNA-seq reads → transcript abundances                            | Salmon                   |
| C02 | aggregate-gene-expression      | Transcript abundances → gene count matrix                        | tximport or equivalent   |
| C03 | differential-expression        | Expression matrix and design → effect estimates and significance | DESeq2                   |
| C04 | identify-gene-fusions          | RNA-seq reads → fusion candidates                                | STAR-Fusion              |
| C05 | corroborate-gene-fusions       | Fusion candidates and genomic SVs → corroborated events          | GenomicRanges/custom CLI |
| C06 | pathway-enrichment             | Gene list or ranked results → enriched pathways                  | clusterProfiler          |

### Group D — Genome instability and complex structural variation

| ID  | SKILL                                       | Inputs → outputs                                            | Candidate tools                       |
| --- | ------------------------------------------- | ----------------------------------------------------------- | ------------------------------------- |
| D01 | infer-mutational-signatures                 | Mutation calls → signature exposures                        | Signature analysis libraries          |
| D02 | predict-homologous-recombination-deficiency | Required mutation features → HRD score                      | HRDetect                              |
| D03 | infer-whole-genome-duplication              | Allele-specific copy number → WGD classification            | Published WGD criteria                |
| D04 | infer-copy-number-signatures                | CNA segments → CNA signature exposures                      | Published CNA signature methods       |
| D05 | detect-chromothripsis                       | SVs and CNA segments → chromothripsis events                | ShatterSeek                           |
| D06 | detect-extrachromosomal-dna                 | Alignments and amplified intervals → ecDNA classifications  | AmpliconArchitect, AmpliconClassifier |
| D07 | construct-genome-graph                      | SVs, coverage and copy number → genome graph                | JaBbA                                 |
| D08 | classify-complex-rearrangements             | Genome graph → BFB, pyrgo, rigma, tyfonas and other classes | gGnome                                |
| D09 | detect-seismic-amplification                | Copy-number and structural features → event calls           | Published criteria                    |
| D10 | identify-breakpoint-clusters                | SV breakpoints → significant clusters                       | ClusterSV                             |

### Group E — Recurrent alteration and driver discovery

| ID  | SKILL                                  | Inputs → outputs                                                   | Candidate tools                                        |
| --- | -------------------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------ |
| E01 | map-alterations-to-genes               | Variants and gene annotations → gene-level events                  | GenomicRanges, bedtools                                |
| E02 | quantify-mutation-burden               | Variant events → sample/gene burden summaries                      | Custom CLI                                             |
| E03 | identify-recurrent-copy-number-regions | Cohort CNA segments → significant hotspots                         | GISTIC2                                                |
| E04 | identify-recurrent-breakpoint-regions  | SVs and genomic covariates → significant hotspots                  | FishHook                                               |
| E05 | associate-alterations-with-expression  | Alteration status and expression → gene-level associations         | DESeq2                                                 |
| E06 | assess-cross-cohort-replication        | Cohort-level associations → replication statistics                 | Statistical/custom CLI                                 |
| E07 | identify-small-variant-drivers         | Somatic mutations → candidate driver genes                         | dNdScv, OncodriveFML, OncodriveCLUSTL, ActiveDriverWGS |
| E08 | integrate-driver-evidence              | Candidate genes and molecular evidence → integrated evidence table | Custom CLI                                             |
| E09 | construct-alteration-matrix            | Annotated events → sample-by-feature matrix                        | Custom CLI                                             |
| E10 | generate-oncoplot                      | Alteration matrix → oncoplot and underlying plot data              | ComplexHeatmap or equivalent                           |

### Group F — Statistical analysis of genomic features

| ID  | SKILL                             | Inputs → outputs                                                | Candidate tools          |
| --- | --------------------------------- | --------------------------------------------------------------- | ------------------------ |
| F01 | compare-event-frequencies         | Feature matrix and group labels → effect sizes and significance | Fisher/chi-square tests  |
| F02 | compare-feature-distributions     | Numeric features and groups → effect sizes and significance     | Wilcoxon and other tests |
| F03 | analyse-feature-cooccurrence      | Binary feature matrix → co-occurrence/exclusivity statistics    | SELECT or equivalent     |
| F04 | cluster-genomic-profiles          | Feature matrix → sample/feature clusters                        | Hierarchical clustering  |
| F05 | reduce-feature-dimensions         | Numeric matrix → low-dimensional representation                 | PCA                      |
| F06 | model-event-associations          | Event and covariate matrix → regression coefficients            | Logistic regression      |
| F07 | quantify-genomic-hotspot-activity | Hotspots and sample events → sample-level activity matrix       | GenomicRanges/custom CLI |

### Group G — Mitochondrial genome analysis

| ID  | SKILL                               | Inputs → outputs                                            | Candidate tools            |
| --- | ----------------------------------- | ----------------------------------------------------------- | -------------------------- |
| G01 | extract-mitochondrial-reads         | Whole-genome alignments → mitochondrial reads               | samtools                   |
| G02 | mitigate-numt-artefacts             | Mitochondrial alignments → filtered reads                   | RtN!                       |
| G03 | call-mitochondrial-variants         | Filtered tumour/normal reads → mtDNA variants               | VarScan2                   |
| G04 | filter-mitochondrial-variants       | mtDNA calls and read evidence → filtered calls              | Custom CLI                 |
| G05 | estimate-mitochondrial-copy-number  | Nuclear and mitochondrial coverage → mtDNA copy number      | Published formula          |
| G06 | quantify-mitochondrial-heteroplasmy | Variant read counts → heteroplasmy measurements             | Custom CLI                 |
| G07 | annotate-mitochondrial-impact       | mtDNA calls → functional consequence and affected complexes | VEP, reference annotations |
| G08 | summarise-mitochondrial-burden      | Annotated mtDNA variants → sample-level mutation burden     | Custom CLI                 |

### Group H — Clinical integration and prognosis

| ID  | SKILL                                 | Inputs → outputs                                                    | Candidate tools              |
| --- | ------------------------------------- | ------------------------------------------------------------------- | ---------------------------- |
| H01 | harmonise-clinical-outcomes           | Clinical tables → canonical outcome table                           | Custom CLI                   |
| H02 | integrate-molecular-clinical-features | Molecular matrices and clinical outcomes → analysis cohort          | Custom CLI                   |
| H03 | estimate-survival-curves              | Survival times, events and groups → KM estimates                    | R survival                   |
| H04 | fit-cox-survival-model                | Outcomes, molecular features and covariates → hazard ratios and CIs | R survival                   |
| H05 | assess-survival-model-assumptions     | Fitted survival model → diagnostic results                          | cox.zph and related methods  |
| H06 | select-prognostic-features            | Survival dataset and candidate features → selected features         | glmnet                       |
| H07 | evaluate-prognostic-model             | Model and evaluation data → performance metrics                     | Established survival metrics |
| H08 | generate-survival-report              | Model outputs → forest plots, survival plots and result tables      | R plotting libraries         |

### Group I — Reproducible research

| ID  | SKILL                      | Inputs → outputs                                                           |
| --- | -------------------------- | -------------------------------------------------------------------------- |
| I01 | record-provenance          | Execution information → provenance manifest                                |
| I02 | verify-result-dataset      | Observed and expected datasets → verification report                       |
| I03 | generate-scientific-report | Analysis artifacts → human-readable report                                 |
| I04 | compare-published-results  | Observed results and published reference results → reproduction assessment |

## 9. Data contracts

The product shall use established scientific data formats wherever feasible.

| Data object              | Proposed representation             |
| ------------------------ | ----------------------------------- |
| Sequencing reads         | FASTQ                               |
| Aligned sequencing reads | BAM/CRAM and index                  |
| Small variants           | VCF/BCF                             |
| Structural variants      | VCF, BEDPE or documented equivalent |
| Copy-number segments     | SEG or versioned tabular schema     |
| Genomic intervals        | BED                                 |
| Gene annotations         | GTF/GFF                             |
| Gene expression          | Gene-by-sample numeric matrix       |
| Sample alterations       | Sample-by-gene/event table          |
| Molecular features       | Sample-by-feature matrix            |
| Clinical outcomes        | Versioned tabular schema            |
| Statistical results      | Versioned tabular schema            |
| Execution provenance     | JSON                                |
| Dataset manifests        | YAML or JSON                        |
| Verification results     | JSON plus human-readable summary    |

Data contracts shall specify:

- Required columns and data types.

- Identifier namespaces.

- Reference genome and annotation versions.

- Coordinate conventions.

- Missing-value semantics.

- Units and measurement scales.

- Sample and patient relationships.

- Unique keys and cardinality.

- Permitted categorical values.

- Validation rules.

Inputs that do not satisfy the contract shall produce explicit errors.

No SKILL shall silently convert genome builds, discard unmatched samples or reinterpret missing values as negative findings.

Study-specific data formats shall be handled by adapters rather than introducing study-specific assumptions into generic SKILLs.

## 10. Verification architecture

### 10.1 Benchmark registry

Each SKILL shall be associated with one or more registered benchmark datasets.

A benchmark record shall contain:

- Benchmark identifier and version.

- SKILL being evaluated.

- Input dataset location and accession.

- Input file checksums.

- Reference genome and annotation versions.

- Expected output dataset location.

- Expected output checksums.

- Source of expected results.

- Scientific method and parameter requirements.

- Comparison method.

- Acceptance thresholds.

- Data and software licensing information.

- Estimated runtime and resource requirements.

- Known limitations.

### 10.2 Benchmark independence

The reference result must be established independently of the implementation under test.

Acceptable benchmark sources include:

1. Published source or supplementary datasets.

2. Curated community truth sets.

3. Results from established independent reference implementations.

4. Analytical solutions to deliberately constructed test cases.

5. Independently generated synthetic datasets with known truth.

An output generated by the new implementation shall not subsequently be designated as its own scientific ground truth.

Synthetic fixtures may establish algorithmic correctness but shall not, by themselves, be considered evidence of real-world biological validity.

### 10.3 Verification methods

The comparison method shall be appropriate to the scientific output.

Examples:

| Output                            | Verification method                                   |
| --------------------------------- | ----------------------------------------------------- |
| Deterministic data transformation | Exact canonicalised comparison                        |
| Numeric statistics                | Absolute/relative tolerance                           |
| Small-variant calls               | Precision, recall and F1 against truth regions        |
| Structural-variant calls          | Breakpoint and event-type matching                    |
| Copy-number segments              | Interval overlap and copy-number agreement            |
| Expression quantification         | Gene-level error and concordance                      |
| Differential expression           | Effect-size, direction and significance concordance   |
| Driver rankings                   | Gene-set overlap and ranking concordance              |
| HRD score                         | Score tolerance and classification agreement          |
| Complex rearrangement calls       | Event-level classification and localisation           |
| Survival model                    | Coefficient, hazard-ratio and CI agreement            |
| Prognostic feature selection      | Selected-feature agreement and prediction concordance |
| Figures                           | Comparison of underlying plotted data                 |

Acceptance thresholds shall be established before implementation and must not be relaxed solely to permit a failing implementation to pass.

### 10.4 Levels of verification

**Level 1 — Software verification**

Does the software behave correctly on controlled inputs, including invalid and boundary cases?

**Level 2 — Scientific benchmark verification**

Does the SKILL reproduce an independently established result on a suitable reference dataset?

**Level 3 — Composability verification**

Can the SKILL consume outputs from other compatible SKILLs and produce valid downstream results without undocumented intervention?

**Level 4 — Study reproduction**

Can a combination of SKILLs reproduce independently published findings using the available original study data?

**Level 5 — Generalisation verification**

Can the same reusable SKILL operate successfully on data from a different cohort or disease context?

A released SKILL must satisfy Levels 1 and 2. Compatible SKILL combinations must satisfy Level 3. Study meta-SKILLs are evaluated at Level 4.

Level 5 is required for SKILLs claimed to be validated across multiple cancer contexts.

## 11. Candidate benchmark resources

Benchmark acquisition and verification shall precede implementation.

Candidate resources include:

| Capability                   | Candidate benchmark source                                     |
| ---------------------------- | -------------------------------------------------------------- |
| Germline SNV/indel calling   | NIST Genome in a Bottle                                        |
| Somatic variant calling      | SEQC2 HCC1395/HCC1395BL                                        |
| Somatic structural variation | SEQC2 and published cancer SV truth sets                       |
| Copy-number analysis         | HCC1395 cell-line benchmarks and application example datasets  |
| RNA quantification           | SEQC/MAQC reference RNA and spike-in data                      |
| Differential expression      | Bioconductor reference datasets and published DE results       |
| Recurrent CNAs               | GISTIC2 example datasets and HGSOC supplementary data          |
| Breakpoint hotspots          | FishHook examples and HGSOC published hotspot data             |
| HRD                          | HRDetect reference datasets                                    |
| Complex rearrangements       | ShatterSeek, JaBbA and AmpliconSuite examples                  |
| Driver discovery             | dNdScv reference examples and published cancer driver analyses |
| Mitochondrial variants       | Published mtDNA mixtures and mitochondrial benchmark datasets  |
| Survival analysis            | R survival example datasets and independent model outputs      |
| HGSOC integration            | Nature Communications source and supplementary data            |

These are candidate resources, not yet approved benchmark input/result pairs.

Before selection, the development agent must confirm that:

- Both the necessary inputs and expected outputs are accessible.

- The required software and reference data can be obtained.

- Licensing permits the intended use.

- The benchmark is appropriate for the scientific capability.

- The comparison is sufficiently discriminating.

- Runtime and storage requirements are acceptable.

If a suitable benchmark cannot be established, the associated capability shall not be declared verified.

## 12. Reference meta-SKILL

The initial meta-SKILL shall be named `reproduce-hgsoc-structural-diversity-2025`.

It shall support the following analytical branches.

### Branch 1 — Integrated mutational landscape

- Acquire accessible variant datasets.

- Harmonise sample identities and coordinates.

- Map genomic alterations to genes.

- Quantify alteration burdens.

- Construct integrated alteration matrices.

- Generate mutation landscape summaries and oncoplots.

- Compare results with published source data.

### Branch 2 — Recurrent alterations and candidate drivers

- Identify recurrent CNA and SV regions.

- Map affected genes.

- Integrate expression data.

- Calculate alteration-associated differential expression.

- Assess replication across cohorts.

- Integrate small-variant driver evidence.

- Generate candidate driver evidence tables.

### Branch 3 — Genome instability and event dependencies

- Establish HRD and WGD classifications.

- Identify or import complex rearrangement events.

- Construct a sample-by-event matrix.

- Quantify event frequencies.

- Analyse event co-occurrence and exclusivity.

- Compare HRD-associated and WGD-associated event profiles.

- Reproduce published association statistics.

### Branch 4 — Mitochondrial genome analysis

- Identify or import mitochondrial variants.

- Apply quality and functional filters.

- Calculate heteroplasmy and mutation burden.

- Integrate nuclear genomic features.

- Evaluate molecular associations.

### Branch 5 — Prognostic modelling

- Harmonise clinical outcomes.

- Integrate clinical and molecular features.

- Fit adjusted Cox proportional-hazards models.

- Perform regularised prognostic feature selection.

- Evaluate model assumptions.

- Reproduce published model statistics where sufficient inputs exist.

## 13. Study reproduction targets

The following published results shall be considered candidate integration acceptance targets.

| Target | Published result                                              |
| ------ | ------------------------------------------------------------- |
| R01    | Cohort composition of 324 tumours                             |
| R02    | HRD and WGD prevalence and association                        |
| R03    | Recurrent CNA regions and their alteration types              |
| R04    | Structural variation enrichment around CCNE1                  |
| R05    | CNA- and SV-associated candidate driver genes                 |
| R06    | Small-variant candidate driver genes                          |
| R07    | Relative contribution of structural and small-variant drivers |
| R08    | Complex SV frequencies                                        |
| R09    | Relationships between HRD, WGD and complex SVs                |
| R10    | Mitochondrial mutation burden and heteroplasmy                |
| R11    | Association of genomic features with overall survival         |
| R12    | Regularised prognostic feature selection                      |

Each target shall undergo a data-availability assessment before becoming a committed acceptance test.

The meta-SKILL must report the status of each target as:

- Reproduced from original inputs.

- Reproduced from published intermediate data.

- Partially reproduced.

- Failed verification.

- Blocked by unavailable data or dependencies.

Substitute datasets may verify individual SKILLs but shall not be presented as reproduction of the HGSOC study.

## 14. Execution architecture

SKILLs should be portable across compatible agent environments.

The default development environment shall be Linux, with support for execution from a local workstation where resource requirements permit.

The product shall provide:

- Version-pinned computational environments.

- Explicit resource requirements.

- A standard mechanism for invoking computational tools.

- A standard mechanism for invoking benchmark tests.

- Persistent execution logs.

- Failure handling.

- Resumable or cached execution where appropriate.

- Machine-readable result and provenance manifests.

The LLM may select and configure SKILLs, but the executed workflow shall be recorded so that it can subsequently be reproduced without requiring the same LLM decisions.

The choice of workflow engine, package manager, container runtime and implementation language shall be determined through ADRs.

## 15. Development methodology

Development shall use the coding-harness repository:

[https://github.com/iandonaldson/coding-harness](https://github.com/iandonaldson/coding-harness)

The product description shall be transformed into thin, independently useful and testable vertical feature slices using elephant carpaccio.

Each slice shall deliver a working scientific capability or a meaningful extension to an existing capability.

A slice shall not consist solely of:

- Creating directory structures.

- Writing placeholder SKILL definitions.

- Installing an application.

- Writing unverified computational code.

- Generating test expectations from the implementation being tested.

Each scientific slice shall include:

1. Investigation of existing capabilities.

2. Selection and registration of benchmark data.

3. Definition of input/output contracts.

4. Definition of acceptance criteria.

5. Implementation or integration of the required tools.

6. Implementation of the SKILL recipe.

7. Automated execution of scientific verification.

8. Independent review.

9. Documentation and session hand-off.

The coding harness's existing rules concerning branches, ADRs, progress logs, feature status, testing and independent review shall apply.

Prototype mode may be used for autonomous development subject to its existing hard stops.

The development agent shall not modify benchmark expectations, suppress failing tests or mark unverified slices as complete.

## 16. Constraints

- Publicly accessible and appropriately licensed data shall be preferred.

- Controlled-access datasets shall not be acquired without explicit authorisation.

- Large datasets shall not be committed to Git.

- Dataset downloads shall be checksum-verified.

- Computational and storage budgets shall be explicit.

- External infrastructure and expenditure require authorisation.

- Existing scientific applications shall be preferred over new implementations.

- Human genomic and clinical data shall not be transmitted to external AI services without appropriate authorisation.

- The product is research software, not a clinically validated system.

## 17. Success criteria

Version 1 shall be considered successful when:

1. Every released SKILL has a documented scientific purpose and versioned input/output contracts.

2. Every released SKILL has at least one accessible, independently established benchmark input/result pair.

3. All released SKILLs pass automated software and scientific verification.

4. Every compatible SKILL combination passes applicable composition tests.

5. The HGSOC meta-SKILL reproduces the pre-agreed subset of published results for which sufficient original inputs are accessible.

6. The meta-SKILL explicitly identifies results that cannot be reproduced.

7. At least one meaningful multi-SKILL workflow succeeds on a cancer cohort other than HGSOC.

8. All reported results retain sufficient provenance for repeat execution.

9. A new development agent can resume work from repository state without requiring prior conversational context.

10. No feature is declared complete solely because the underlying code executes successfully.

## 18. Open questions

[OQ-1] Should the product target Codex exclusively or support all Agent Skills-compatible environments? — Product owner, before architecture selection.

[OQ-2] Should SKILL execution be orchestrated directly by agents, by a workflow engine, or by both? — Product owner, before orchestration slices.

[OQ-3] What computational, storage and financial budgets are available? — Product owner, before resource-intensive slices.

[OQ-4] Should the original study software versions be preserved in separate environments alongside modern supported versions? — Product owner, before method integration.

[OQ-5] Which public HGSOC source datasets contain sufficient independent inputs and expected outputs to establish integration acceptance tests? — Investigation during planning.

[OQ-6] What minimum evidence is required to classify a SKILL as scientifically verified? — Product owner, before benchmark framework implementation.

[OQ-7] Should the project incorporate externally maintained SKILLs directly or maintain locally verified recipes that reference external applications? — Architecture decision.

[OQ-8] Which second cancer cohort shall be used to demonstrate generalisation? — Product owner, before generalisation testing.

[OQ-9] What project and data redistribution licences shall apply? — Product owner, before public release.

[OQ-10] How should Codex sessions be chained under the coding harness, given that its current session hooks and several supporting SKILLs are Claude Code-specific? — Architecture investigation.

[OQ-11] Which HGSOC reproduction targets constitute the minimum viable product, and which belong to subsequent releases? — Product owner, following the data-availability audit.

[OQ-12] Shall new benchmark datasets and reference results be approved separately from implementation changes by an independent evaluator? — Product owner, before autonomous development.
