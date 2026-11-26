# Maintain the agent guides

## Install or update a destination

The distribution consists of `AGENTS.md` and the contents of `.agents/`. Keep source-repository maintenance material outside that directory.

For a fresh destination, copy the distribution, merging any existing instructions. The destination owns its optional `.agents/project.md` and `.agents/rules/`. Their [maintenance rules](../AGENTS.md#maintain-project-guidance) travel with the distribution.

For an update, inspect the destination's working changes and its differences from the installed revision. Preserve current local constraints, custom checks, and unrelated edits. Merge local additions into their appropriate destination files and update incoming links before removing superseded copies. Verify the installed root and its links in the destination.

## Decide whether to change a rule

Start with the decision the agent got wrong and the evidence for it. Check which guide the task would reach. If the right instruction was missed, fix its trigger. If the agent read it and still chose incorrectly, clarify the condition or give a distinguishing example. For a recurring fault that types, tests, or tools can prevent, exercise that safeguard against a known failure and retire any prose it supersedes.

Give each rule one home. The root owns authority and completion, the topic guides own conditional methods, and destination repositories own their facts and tools. Keep a new rule only if you can name a task where it changes a decision.

## Verify a revision

Copy `AGENTS.md` and the entire `.agents/` directory into an empty destination. Check links, anchors, and guide reachability there. Rehearse an update to a customized installation and check that its index, linked rules, and unrelated edits survive. Follow a scoped task from the index to its required check, and an unrelated task through its own route. Walk a link fix, a read-only architecture review, and a public contract change from the installed root.

For consequential changes, use the [comparison procedure and acceptance cases](scenarios.md). Compare correctness, authority, and the evidence behind the final claim before comparing cost. Static checks establish package integrity. Claims about behavior require observations from fresh sessions.
