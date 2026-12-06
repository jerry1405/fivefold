# Architecture

How the project is split, why, and what belongs where.

## The six layers

The system is layered so that each concern can be reasoned about, tested and replaced on its own.

| Layer | Responsibility | Directory | State |
|---|---|---|---|
| **World** | The environment, entities, resources, rules, state and measurable consequences. Typed, located problems with a severity the simulation tracks. | `systems/world/` | Frontier |
| **Knowledge** | Who knows what. Access control, propagation, distortion, memory, forgetting. | `systems/knowledge/` | Implemented inside accounting; awaiting extraction |
| **Accounting** | Evaluates a contribution and estimates its contextual value. The Contribution Index and the AI Accountant. | `systems/accounting/` | **Working** |
| **Economic** | Converts validated contribution into reward and economic leverage. | `systems/economy/` | Specified |
| **Governance** | Audits valuation, handles exceptional cases, changes the rules. | `systems/governance/` | Specified |
| **Ledger** | Records transactions, ownership and contribution history. | `systems/ledger/` | Specified |

Narrative sits alongside rather than inside this stack: the world model does not know what a story is, and the stories do not reach into the simulation except through authored interventions.

## One brain, many bodies

```
SimCore  ──  the simulation. Engine-agnostic. Owns all truth.
   ↑
GameSession  ──  the game's rules: turn flow, action economy, win/lose,
                 impact ledger, counterfactual. Engine-agnostic. No rendering.
   ↑
A View  ──  the skin. pygame, terminal, web, or eventually Unreal Engine 5.
```

A new presentation is **just another View**. It changes nothing in the rules or the simulation. This is enforced rather than hoped for: a terminal View that shares no code with the graphical one runs the same game, and a headless runner drives both through the same contract.

Everything crosses one boundary — **the contract** — which is frozen and additive-only, and has a JSON wire format so a UE5 or browser client can drive the simulation across a process boundary.

## Where the LLM is allowed to be

Only at the edges, and never inside the tick.

```
player proposes ─▶ [EDGE] model judges ─▶ decision record (plain data)
                                              │
                                              ▼
                             contract intent ── through the wall
                                              │
                                              ▼
                        [SIM] hard gate re-validates ─▶ authored effect
                                              │
                                              ▼
                              world state ─▶ the Index prices it
```

The model's output is captured as a schema-validated record. Only that record enters the simulation, and the simulation **replays from the record** rather than re-calling the model. Deterministic tests use a scripted stand-in; the golden master never makes a network call.

Two gates:

- **Soft gate** (the model, at the edge) — *will this character deal with you, and on what terms?*
- **Hard gate** (the simulation, deterministic) — *is this mechanically valid: real problem, capital present, preconditions met?*

The soft gate can only ever narrow what the hard gate already allows. It can never grant something the rules forbid.

## Knowledge gating

Before any character speaks, a knowledge-distribution layer builds a view specific to that character, selected by role, region, occupation, story importance, knowledge tier, memory and world progression.

The gate is enforced by **what goes into the view**, never by asking a model to forget. Privileged fields are not sent. A character cannot leak what was never given to them.

Information travels through a social graph with delay, per-hop fidelity loss and echo caps — a hundred people repeating one rumour is not a hundred witnesses. Character memory and world state are allowed to disagree: someone may sincerely believe a thing that is no longer true. A false claim can still move a market.

### Dialogue tiers

| Tier | What it is | Cost | Used for |
|---|---|---|---|
| **1 — belief to line** | Held belief rendered into words by authored templates. Deterministic, no model call. | Free | The large majority of characters |
| **2 — live model at the edge** | A real negotiation or judgement that gates something. | Expensive, bounded, flag-gated | The few interactions where persuasion actually decides an outcome |

Both tiers exist in the accounting layer today. Tier 1 should stay the default; a populated world in which every character is a live model call is a cost and latency problem, not a design.

## Non-negotiables

1. **The wall.** Every action passes through the contract.
2. **The contract is frozen.** Additive changes only; older bodies keep working.
3. **The golden ritual.** The locked baseline stays byte-identical; new mechanics are captured additively.
4. **Flag-gate new mechanics off** by default.
5. **Determinism.** Seeded and byte-reproducible. Anything non-deterministic runs at the edge and enters as recorded data.
6. **The LLM only at the edges.** It never holds quantitative state and never mutates world truth.
7. **The authored causal model is load-bearing.** The model proposes; the simulation validates.

## Conventions

- Each layer directory carries a `README.md` stating its purpose, its current state and its open questions.
- A layer's README is the authority on that layer. [`docs/master-archive.md`](master-archive.md) is the authority on the project.
- Status tags used throughout: **[CANON]** settled, **[DRAFT]** worked out but not locked, **[OPEN]** genuinely undecided.
- Narrative material is canon only when tagged as such. A story idea does not become world history by being written down.
