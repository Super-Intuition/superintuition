# Transactions

A transaction is a way to group several reads and writes together into a logical unit. It either suceeds (commit) or fails (abort/rollback).

We do it this way to make error handling simpler and ensure safety guarantees. A lot of concurrency issues and error scenarios can be handled with this concept.

## ACID

### Atomicity
Atomicity in databases is when a group of writes that cannot be completed because of some fault gets aborted.

The faults can occur from various reasons such as process crash, network interruption or full disk. This allows for safe retries. 

Atomicity is NOT:
- something that can be broken down into smaller parts.
- concurrency related

TODO: include tradeoffs, examples, must have, exceptions, failure modes.

### Consistency
Consistency in databases is when a data's truths/laws/rules/invariants is preserved and valid during transactions.

This is enforced through declared rules such as constraints, triggers and cascades.

Even if database is constrained, complex invariants can be difficult to model and depends on the application's responsibility.

TODO: include tradeoffs, examples, must have, exceptions, failure modes.

### Isolations
Isolation in databases is when concurrent transactions produce the same result as if they had run serially. 

ie. they are isolated and don't step on each others toes and prevent scenarios such as race conditions.

TODO: include tradeoffs, examples, must have, exceptions, failure modes.

### Durability
Durability in databases is whether data persists after transactions.

Perfect durability doesn't exists and is subject to laws of nature. No perfect guarantees here, only risk reduction techniques.
