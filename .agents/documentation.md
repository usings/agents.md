# Documentation

## Write for a reader's task

Identify the reader, their starting knowledge, and what they should be able to do or understand. Lead with the result or question answered. Place prerequisites and warnings before the actions they govern. Give a procedure an observable completion condition.

For an explanation, follow a representative path from the initiating action through the decisions that matter to the outcome the reader sees. Link the relevant entry points. For agent-facing material, prioritize local constraints, rationale, and pitfalls that would be costly to rediscover.

## Organize and name things

Keep a concept's definition, rules, and exceptions together. Split by reader task or conditional branch. Use steps for sequences and tables for comparable facts. Add an example or diagram when it resolves an ambiguity. Explain when a linked reference will help.

Use the project's terms and the exact public names of commands, flags, symbols, and controls. Reuse its glossary. When a term has multiple meanings, use an example to distinguish them. Name the actor and action, put conditions close to the instruction, and replace vague claims with specific behavior. Preserve qualifications that affect correctness.

## Verify and maintain

- Check commands, defaults, errors, and compatibility against the implementation, runtime, specification, or authoritative documentation for the relevant version. For design rationale, use the [decision evidence](engineering.md#explain-behavior-and-decisions).
- Run changed examples under the stated prerequisites. Inspect outputs and side effects. Identify unrun examples and the limits of a source-only check. Validate changed links, anchors, and rendered structure with the project's available tools.
- Keep shared facts in one authoritative place. Edit the source of generated material. Update stale names, duplicate instructions, and incoming links when the documented interface changes.
- Record a costly design trade-off when a future reader would otherwise miss its reason. Mark superseded decisions and scope historical instructions to the supported version or migration that still needs them.
