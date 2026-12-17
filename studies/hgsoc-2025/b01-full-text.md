# B01 · Full-text check of the Figure 4B population

2026-12-17 · Planning follow-up to the [reconciliation report](b01-reconciliation.md)

**No explanation found in the full article.** The authors state in Statistics and reproducibility that “No data were excluded from the analyses except where stated.” The text gives no Figure 4B rule that would explain why its HRD and WGD groups are each one smaller than the corresponding Figure 4C counts. This leaves B01 revision 0 blocked. It does not establish a caption error.

## What was checked

I retrieved [Ewing et al., full-text XML](https://pmc-oa-opendata.s3.amazonaws.com/PMC12215056.1/PMC12215056.1.xml) from PMC. The SHA-256 matched the registered article P, `a95112743e7b5415c12aa87162159a4ff20efe4ee2e6afed36bb11fcf9a9bc4d`. I searched the article body and captions for the conflicting counts, denominators, single-sample changes, exclusions, missingness, filtering, quality control and group definitions, then checked the relevant passages in context. The section identifiers below refer to that XML. Figure 4C's printed diagonal requires visual inspection of the figure, as documented in the earlier report.

| Article location | Implication for the discrepancy |
|---|---|
| [Results, Sec3](https://pmc.ncbi.nlm.nih.gov/articles/PMC12215056/#Sec3) | For 324 tumours, both pairs of counts round to 56% HRD and 49% WGD. The prose cannot distinguish them. |
| [Results, Sec4 and Sec6](https://pmc.ncbi.nlm.nih.gov/articles/PMC12215056/#Sec6) | The ambiguity analysis concerns overlapping rearranged regions. The Figure 4 caption reports 181 and 158 in B, describes co-occurrence in C and refers readers to Supplementary Data 1. Its statement about all samples belongs to D. It gives no panel B denominator or explanation of a change in labels. |
| [Methods, Sec11–12](https://pmc.ncbi.nlm.nih.gov/articles/PMC12215056/#Sec11) | Quality control addresses sample identity and contamination. The 206-sample count concerns RNA sequencing. HRDetect predicts deficiency per tumour. No panel B exclusion or revised classification is specified. |
| [Methods, Sec17](https://pmc.ncbi.nlm.nih.gov/articles/PMC12215056/#Sec17) | The authors describe enrichment and co-occurrence separately. Removing HRD and WGD from the principal component analysis concerns variables. It supplies no rule for dropping tumour rows. |
| [Methods, Sec19–20](https://pmc.ncbi.nlm.nih.gov/articles/PMC12215056/#Sec19) | Complete survival and stage data restrict survival models to 277 samples. The authors give no corresponding restriction for Figure 4B. |

Neither the count differences nor the existence of tumours positive for both events identifies an excluded sample. Require panel-specific documentation of the analysis population and labels or a relevant correction before reopening B01. The absence of an explanation triggered a separate suitability review of B01-C. No benchmark or threshold was changed.
