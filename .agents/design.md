# Design

## Define the behavior

Start with the product term in the request that determines what the system must allow or prevent. Look for its definition in the requirements and user examples. Implementation details can explain current behavior without defining the intended policy.

When two plausible definitions would produce different results, choose one concrete case on which they disagree. Show the outcome under each definition. For example, archiving an account might hide its directory entry while allowing sign-in, or it might also revoke access. If the requirements settle that case, design for the documented outcome. Otherwise recommend one outcome and ask the owner which outcome they want for that same case. Keep the proposed contract conditional on that answer.

For a consequential design decision, investigate the assumption most likely to change the recommendation first. Use a focused prototype when an experiment within scope can settle it.

## Choose boundaries

- Write representative caller examples, including failures, when changing an interface. Account for ordering, errors, configuration, and performance where callers depend on them.
- Give each business decision and mutable state an owner that can enforce its invariants. Group things that change together. Separate domain decisions from I/O when that makes the decisions easier to understand or test.
- For a redesign, ask what would meet today's requirements from scratch. Consider removing a feature or layer if the requirement can already be met. Compare credible alternatives by the concepts, hidden state, and contracts a caller or maintainer must understand. Keep adapters that enforce a real boundary. Introduce abstractions when they resolve an observed problem.

## Model state and effects

Represent meaningful alternatives explicitly, including missing, invalid, unknown, and empty values where the domain distinguishes them. Validate untrusted input where it enters. Inside that boundary, rely on the guarantees the owner can actually enforce under mutation and concurrency.

Isolate independent state. For shared state, specify ownership and conflict behavior and enforce it with an appropriate atomic operation, transaction, or lock. Define the identity of an operation before handling retries. Two distinct increments can both apply while a second delivery of the same increment may need deduplication.

For multi-step changes, define what survives an interruption, who owns temporary state, and how recovery works. An atomicity or exactly-once claim needs an implementation mechanism. For evidence about rare orderings, see [checking a model against the implementation](engineering.md#check-the-verification-method).

## Deliver the target

Migrate controlled internal callers and remove the superseded path together. For external contracts or stored data, establish which consumers and versions must coexist. Specify compatibility, deliberate rejection, and rollback or safe roll-forward as appropriate. A staged transition needs a rollout constraint, an owner, and an exit condition. Deliver verifiable increments toward the chosen design.
