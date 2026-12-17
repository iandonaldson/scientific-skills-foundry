# Repository operating contract

- Read documents/product_description.md, documents/harness-design.md, documents/progress.md and documents/decisions.md at session start.
- The current phase is PLANNING. Do not implement scientific tools until a benchmark-backed vertical slice is approved.
- Reuse established tools; keep domain logic out of generic orchestration and study-specific logic out of reusable skills.
- Every released skill requires independently established accessible input and expected output, versioned contracts, reproducible execution, and automated verification.
- Never derive a truth set from the implementation being evaluated. Never weaken a test to pass a slice.
- Four roles are defined in roles/. Use fresh independent sessions for reviews. Role instructions are not a security boundary: implement enforceable permissions and protected benchmark snapshots before enabling automation.
- Stop for credentials, expenditure, infrastructure, destructive actions, controlled data, unresolved scientific assumptions or unexplained test failures.
- Update progress and decision records. Do not mark a feature complete without independent review and evaluator evidence.
- No automatic merging until the orchestrator and gates have been independently tested and approved.
