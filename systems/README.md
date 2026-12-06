# Systems

The six layers. Each is a separate concern that can be reasoned about, tested and replaced on its own.

| Layer | Responsibility | State |
|---|---|---|
| [`world/`](world/) | Environment, entities, resources, rules, state, and typed problems with severity | Frontier |
| [`knowledge/`](knowledge/) | Who knows what: gating, propagation, distortion, memory, forgetting | Implemented inside `accounting/`; awaiting extraction |
| [`accounting/`](accounting/) | The Contribution Index and the AI Accountant | **Working** |
| [`economy/`](economy/) | Validated contribution into reward and leverage | Specified |
| [`governance/`](governance/) | Audit, exceptional cases, rule change | Specified |
| [`ledger/`](ledger/) | Transactions, ownership, contribution history | Specified |

See [`../docs/architecture.md`](../docs/architecture.md) for how they fit together, where the LLM is allowed to run, and the seven non-negotiables.

## The one rule that spans all of them

**The authored causal model is load-bearing.** No layer may let a language model decide what is true. Models write dialogue and propose terms at the edges; the simulation independently re-checks every precondition and owns every number.
