# Engineering

## Explain behavior and decisions

For a question about current behavior, trace a representative input through the entry point, decisions, and state changes to what the caller observes. Use the requirements to establish intent and the implementation or a run to establish behavior. Investigate discrepancies.

For a question about a past choice, find the decision record, introducing commit, or discussion that explains it. Cite the evidence for the reason. When the record is silent, distinguish a plausible explanation from what is known.

## Diagnose and change behavior

- Reproduce a defect through a focused test, request, trace, or controlled example. If reproduction is unavailable, record the missing prerequisite, test the hypotheses you can, and limit the claim.
- Decide whether the state that triggered the failure is valid under the contract. Handle a valid state at the component responsible for it. For an invalid state, trace where it first violated the contract. Filtering a malformed record from a list can hide a writer that lost its ID.
- When successive fixes assume the same premise, predict an observation that would differ if it were false and check it before another patch.
- Derive acceptance cases from the requirement. For a refactor, identify the behavior to preserve and any authorized contract changes. For a repaired defect, leave a regression check that fails for the original reason when practical. Explain the coverage gap if only manual or temporary verification is available.
- For substantial work, deliver thin, verifiable slices. For repeated mechanical edits, check one transformation before automating the rest, then inspect the results. Keep unrelated work out of the diff.

## Choose evidence for the claim

Exercise the boundary where the failure could occur. A local rule may need only a unit test. An integration claim needs a check across the integration. Derive expected values from the requirement, checked examples, or authoritative fixtures independently of the implementation under test. Assert observable results and side effects. Substitute collaborators only beyond the boundary under examination and preserve their relevant behavior.

| Consequence of a missed failure | Evidence to seek |
| --- | --- |
| Authorization permits a forbidden effect | Exercise allowed and denied cases. Inspect protected state after rejection. |
| A migration strands existing data | Use existing records, interrupt a relevant step, and verify recovery or deliberate rejection. |
| A shared contract breaks a consumer | Identify the assumption that makes the change safe. Trace stored fields, wire formats, or other consumers a symbol search can miss. Exercise a representative consumer on the affected version and identify remaining gaps. |
| Retried or conflicting operations corrupt state | Exercise distinct operations, duplicate delivery, and relevant interruption points. Inspect the resulting invariant. |

Control time and mutable state, synchronize explicitly, and bound asynchronous waits. Use public behavior to observe effects. Distinguish product defects, incorrect expectations, and environment failures. Establish a baseline before classifying a failure as pre-existing.

## Check the verification method

Confirm that a harness reaches a usable instance of the intended revision and exercises the entry point and effects in the claim. A ready port alone cannot establish that initialization finished. If a check contradicts observed behavior, determine whether the harness drifted, the contract changed, or the product regressed. Keep a valid expectation intact while investigating.

For a costly failure that depends on rare ordering, model the smallest sequence that can violate the invariant. Map each action to the current code, including writes that can now be interrupted separately. Replay a counterexample when possible. If a false pass would matter and a known-bad variant is cheap to isolate, check that the method catches it. Report the model's bounds and any assumptions the implementation still needs to meet.

## Measure performance

Define the workload, unit, and decision before timing. Confirm that the measured region completes the work and yields correct outputs and error counts. Compare equivalent builds, inputs, and cache conditions. Alternate repeated runs and report their spread. If variation obscures the difference, report it as inconclusive.

Use a profile or counters to attribute a speedup. For surprising throughput, check whether the load generator saturated first. Measure the user path before extending a component result to the whole operation.

## Review and hand off

- Check the intended revision and environment. Exercise the original failure or acceptance path and inspect outputs, side effects, and the final diff for missing callers, unrelated edits, and temporary instrumentation.
- In a review, give the location, impact, and evidence for each finding. Distinguish reproduced defects, reasoned risks, and preferences.
- For an authorized commit, inspect staged changes and exclude unrelated work. After hooks run, inspect the actual commit and working tree. Repeat checks if their inputs changed.
- When delegating within scope, specify the deliverable, constraints, and required evidence. Isolate writers and verify the integrated result. For unfinished work, hand off the target, decisions, evidence, open questions, and next action. On resumption, check that the recorded state still holds.
