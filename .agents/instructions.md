# Agent Instructions

Read when changing agent instructions or evaluating their effectiveness. Keep these guides reusable across repositories; project facts and scoped rules belong in [project context](project.md). Use [Documentation](documentation.md) for content, organization, clarity, evidence, and maintenance.

## Maintain the contract

- Keep only rules that change a decision. State the triggering condition and expected action; distinguish requirements from engineering defaults.
- Give each rule one owner. Put common execution boundaries in [AGENTS.md](../AGENTS.md), conditional methods in topic guides, and destination-specific commands and contracts in project context. Split by task or decision, not line count.
- When an error recurs, identify the mechanism and evidence before editing instructions. Prefer structural enforcement; add prose for judgment that types, tests, or tools cannot enforce. Exercise a new safeguard against the original mistake. Once the safeguard covers the failure, remove prose that only repeats it.
- When replacing an installation, preserve customized facts and local rules before deleting superseded files. Update incoming links and the root routing together; do not retain duplicate instruction trees or erase unrelated files.
- Do not introduce required tools or workflows without evidence that the destination provides them. Keep platform-specific permissions and tool configuration out of generic engineering guidance.

## Verify changes

- Inspect local links and anchors, guide reachability from the root, rule ownership, and conflicts. Use the destination's existing checks when available; a prose-only package does not need a new toolchain for this.
- For consequential rule changes, define acceptance conditions and compare representative tasks in fresh sessions. Check task completion and correctness before comparing cost. Count failed or skipped work explicitly and report variation across runs when claiming improvement.
- Without fresh-session trials, report static findings only. Do not claim that clearer wording has established better agent behavior.
