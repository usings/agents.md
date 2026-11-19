# Engineering

Read when investigating behavior, implementing or reviewing changes, evaluating tests or measurements, or committing changes.

## Establish the target and feedback

- Trace the affected path through callers, state, and dependencies. For a shared contract, identify the assumption that makes the change safe. Check consumers a symbol search can miss, such as stored records or another service reading a wire field. Exercise a representative consumer on the affected version and name any compatibility gap.
- For a defect, observe a failure attributable to it before fixing it: a focused test, request, trace replay, or controlled example. If reproduction is unavailable, record the missing prerequisite, test the hypotheses you can, and limit the eventual claim.
- For new behavior, derive acceptance cases from the requirement. For a refactor, establish the behavior to preserve; name intentional behavior changes separately.
- Choose the least costly check that crosses the boundary where the relevant failure occurs. A unit test is sufficient for a local rule; an integration claim needs evidence across the real integration. Start the application only when the claimed behavior requires it.

## Change with feedback

- When successive fixes depend on the same premise, predict what would differ if it were false and check that observation before another patch.
- For substantial work, complete thin, verifiable slices. Keep acceptance cases aligned with the requirement as interfaces evolve; do not build speculative infrastructure first.
- Leave a durable regression check for a repaired defect when it can exercise the real failure. If only temporary or manual verification is possible, explain why and what regression protection remains absent.
- For repeated mechanical edits, verify one transformation before automating the rest, then inspect and check the resulting artifacts.
- When delegation is permitted and useful, give each worker a bounded deliverable, constraints, and required evidence. Isolate writers by files or worktrees; inspect their artifacts and verify the integrated result yourself.
- Before a handoff or context reset during unfinished work, preserve only what is needed to resume: the target, decisions, evidence, unresolved questions, and next action. Do not maintain a transcript of every step.

## Make checks trustworthy

- Derive expected results from requirements, independently checked examples, or authoritative fixtures. Do not compute them through the implementation or helpers being tested.
- Assert the behavior consumers rely on, including observable effects and failures. Name a plausible incorrect implementation the check would reject; internal restructuring that preserves the contract should not break it.
- Keep the subject real. Substitute collaborators only at boundaries outside the claim, preserving their relevant return shapes and failure behavior. Do not mock away the integration being verified.
- When an effect or its absence is the contract, observe it. For example, a rejected request must leave protected state unchanged; an error response alone does not establish that.
- Control clocks and mutable state, synchronize explicitly, and bound asynchronous waits. Clean up owned processes and resources. Do not add production interfaces merely to inspect internals in tests.
- If a check fails, distinguish a product defect, an incorrect expectation, and an environment failure. Do not weaken an accurate check for a green result. Call a failure pre-existing only with baseline evidence; preserve user work while obtaining it.

## Measure performance

Define the workload, unit, and decision the measurement will inform. Confirm the timed region completes the work and check correct output and error counts. Compare equivalent builds, inputs, and cache conditions. When choosing between alternatives, alternate repeated runs and report their spread. If variation obscures the difference, report it as inconclusive.

Use a profile or counters when attributing a speedup to a particular bottleneck. Measure the user path before extending a component result to the whole operation.

## Increase scrutiny where consequences require it

| Changed behavior | Additional evidence to seek |
| --- | --- |
| Authorization or security boundary | Allowed and denied cases, including forbidden effects that must not occur |
| Persistence or migration | Existing data, partial failure, and a recovery or deliberate rejection path |
| Public contract | Representative producers and consumers, including errors and compatibility expectations |
| Shared state or retries | Conflicting operations, duplicate delivery, and preserved invariants |

Choose additional checks by the consequence of a missed failure. When a concurrency claim relies on a model, apply the [state modeling guidance](design.md#model-state-and-effects).

## Inspect the final artifact

- Verify the intended revision and environment. Exercise the original failure or acceptance path and inspect outputs and side effects. A successful run against a stale build does not cover the change.
- Read the final diff for accidental defaults, missing callers, unrelated edits, and temporary instrumentation. For affected documentation, follow [Documentation](documentation.md).
- For an authorized commit, inspect the staged scope and exclude unrelated user changes. After hooks run, inspect the actual commit and working tree; rerun checks if the artifact they covered changed.
- In a review, report location, impact, and evidence for each finding. Separate reproduced defects from reasoned risks and preferences. Do not manufacture findings to fill a quota.
