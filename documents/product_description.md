# Scientific Skills Foundry — product description v0.2 (planning draft)

## Problem and users
Computational researchers and scientific agents repeatedly reconstruct published methods, tools and data transformations. Scientific Skills Foundry converts publications into reusable executable recipes with independently verified results.

## Scope
A domain-neutral scientific development harness, portable Agent Skills, CLI-backed tools and study-specific meta-skills. The first domain is cancer genomics; the initial reference study is Ewing et al. (2025), DOI 10.1038/s41467-025-60655-y. The detailed CGAS specification remains the domain backlog: https://chatgpt.com/space/page_ff7d6c87016c81918ae3b0c022acb032 . Export its current contents to studies/hgsoc-2025/cgas-product-description.md before finalising planning; do not treat this summary as a replacement.

## Approved decisions
Processed data first; agent-independent Agent Skills standard; local Linux/containers first; independent pre-approved benchmarks; CLI contracts first, workflow engine later; prototype mode with scientific verification gates. Four separate roles: scientific planner, implementer, code reviewer, scientific evaluator.

## Product requirements
- Each reusable capability exposes versioned input/output contracts, a documented scientific recipe, executable tools, independent benchmark pairs and automated comparators.
- Prefer existing skills/tools; build adapters or missing functionality only when necessary.
- Meta-skills compose capabilities with explicit study-specific parameters and can enter at intermediate data stages.
- Pin data, software, references, parameters and random seeds; retain logs and provenance.
- Substitute public benchmarks can verify a skill, but cannot count as reproduction of the original paper.
- Avoid controlled data, clinical-use claims, silent missing-value handling and automatic spending.
- Support testable vertical slices, independent code and scientific verdicts, bounded retry and durable state.

## Success criteria
All released skills pass software and independent scientific tests; applicable composition tests pass; pre-agreed accessible HGSOC results reproduce; unavailable results are explicitly blocked; a second cancer cohort demonstrates generalisation. A new publication can reuse existing capabilities without modifying them for study-specific assumptions. Track reused/new skills, reproduction coverage and verification status.

## Open questions
Budget, exact benchmark pairs, initial reproduction targets, second cohort, licences, historic versus modern software environments, and Codex session/permission implementation. Resolve before dependent slices.
