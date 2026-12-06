# Ledger layer

**State: specified, not built.** Records transactions, ownership and contribution history.

## The distinction that matters

**A ledger confirms that something happened. It does not say whether it was worth anything.**

That separation is deliberate and load-bearing:

| | Question | Layer |
|---|---|---|
| **Ledger** | Did this occur, who owns what, and in what order? | here |
| **Accountant** | What did it accomplish, and what reward is proportionate? | [`../accounting/`](../accounting/) |

The AI Accountant is **not a blockchain validator**. It is an evaluation layer *above* the transaction record. Conflating the two is the standard mistake this project is explicitly avoiding.

## Implementation

Blockchain is **one possible implementation**, not a requirement. It would provide transparent, tamper-resistant records of ownership, transactions and contribution history. It would provide nothing at all towards deciding whether a contribution was valuable.

Choose it only if tamper-resistance against an adversary who can reach the records is actually required. For a single-player simulation it is not; for a shared contribution economy with external participants it may be.

## What already exists

The accounting layer keeps full-fidelity deterministic state: an impact ledger, a resource-lineage DAG recording who produced what and where it went, loan records, and byte-identical save/load. That is a ledger in everything but name, and it is the right starting point.

## Open

Whether this stays an internal record or becomes an externally verifiable one — a decision that depends entirely on the unresolved question of whether the contribution economy ever has participants outside the simulation.
