# Accounting layer — the Contribution Index and the AI Accountant

**State: working.** This is the most developed layer in the project and the only one with running code.

> **Document hierarchy.** [`../../docs/master-archive.md`](../../docs/master-archive.md) is the authority on the project. Within this layer, `DESIGN.md` is the design north star, `AGENTS.md` is how to work in the code, and `SCENARIOS.md` covers adding worlds. Where `DESIGN.md` and the master archive disagree about scope, the archive wins; where they disagree about this layer's internals, `DESIGN.md` wins.

## What it does

It answers one question: **how much was that action actually worth?**

Two players cut the same quantity of wood. A fixed-reward system pays them equally. This layer asks what the wood is worth given the state of the world — whether it relieved a real shortage, whether it would have happened anyway, and who should be credited up the production chain.

The Accountant is an **observer, not a planner**. It pays out only when a resource does realised stabilising work — when it is actually consumed to meet a real need — prices at fair value so solving a crisis is rewarded rather than zeroed out, and polices exploitation: hoarding a cornered stock during scarcity draws a holding fee.

**The core principle: the Index is a CALCULATOR, not the game.** Never hardcode a scenario into it. Every time a scenario becomes a special case inside the Index, the calculator has been mistaken for the game.

## Quickstart

```bash
pip install pygame
python check.py        # the foundation gate — must print FOUNDATION HOLDS
python game.py         # the 2D click-sim
python view_text.py    # the same game in the terminal — a second body
python view_play.py <world>   # any registered world, through the contract
```

`python check.py` runs before and after every change. If it was green before and red after, something regressed.

## What is built

- **Frozen contract (v1.5, additive-only).** The wall every action passes through, with a JSON wire format a UE5 or browser client can drive.
- **Seven worlds as pure data** — `frostpine`, `tidewater`, `guildhall`, `plaguewatch`, `emberforge`, `dustveil`, `fallowmere`. Each fires a real crisis, save/loads byte-identically and drives through the contract. Adding a world is one data entry, and a test enforces that claim.
- **A universal Index.** Layer 2 prices any registered need through a data-defined registry, with no per-scenario scoring code.
- **Causal attribution.** A resource-lineage DAG credits the original producer backwards through the chain, and a **ghost-sim counterfactual** re-runs the world without the player's action to answer *would this have happened anyway?*
- **Knowledge propagation.** A social graph with delay, per-hop fidelity loss and echo caps — a hundred people repeating one rumour is not a hundred witnesses. Deterministic, rule-based, no model in the loop.
- **Reputation as propagated deeds.** Not a proxy: it reuses the propagation engine keyed by subject agent instead of by resource, on its own RNG so the economic stream stays byte-identical. `standing = contribution × reach`. Reputation can lag the truth and can never exceed it.
- **An intervention ladder** gated on reputation and capital — relief shipment, capital, crew, granary, trade route — scenario-agnostic.
- **A live negotiation agent at the edge** (opt-in, off in tests). See below.
- **A locked golden master** — 16 scenarios, 225 metrics, byte-identical — and 21 gates in `check.py`.

## The LLM, and where it is not

The merchant negotiation is the one place a live model runs, and it converts a deterministic gate into two:

| Gate | Question | Who answers | Where |
|---|---|---|---|
| Soft | Will this merchant deal with me, and on what terms? | the model | the edge, between turns |
| Hard | Is the deal mechanically valid? | the simulation | inside the tick |

The soft gate can only ever **narrow** what the hard gate already allows. The model never runs inside the tick; its output is captured as a schema-validated record, and the simulation replays from the record rather than re-calling it. The merchant sees a deliberately partial view — observed market prices, his own capital, public facts, and what word has reached him about you — and never the Accountant's fair value, which is the player's edge alone.

Bounded: at most three evaluations per negotiation, strict output schema, fail-closed on refusal or error so it can never fabricate an acceptance.

## Known maintenance

Four items, all confined to the single flag-gated edge adapter. None touches the simulation or the golden master.

1. The adapter's default model is a generation behind — a current equivalent is roughly ten times cheaper for the same role. The swap must be paired with an explicit low-effort setting and more output headroom, or adaptive thinking will eat the token ceiling and silently truncate decisions into false declines.
2. Forced tool choice is now rejected by the models the adapter escalates to, so the documented "override for complex deals" path fails every time. Fix: structured output keyed to the decision schema, or automatic tool choice with the strict flag that is already set.
3. The persona cache may never engage — a short persona can fall below the minimum cacheable prefix, making the caching in the cost model imaginary. Verifiable by asserting a non-zero cache read.
4. The design doc names one default model in its reference section and another in its implementation note; the code agrees with the second.

## Layout

| File | Role |
|---|---|
| `contract.py` | The wall. Intents, events, snapshots. Frozen, additive-only. |
| `simcore.py` | Facade over the world — the only thing a body touches. |
| `world.py` | The clock: production → market → consumption → belief → surveillance. |
| `session.py` | Game rules: turn flow, action economy, win/lose, impact ledger, counterfactual. No rendering. |
| `scenario.py` | Worlds as data: resources, drivers, needs, markets, population, capital. |
| `accountant.py`, `lineage.py` | Fair value, realised-effect payout, hoard surveillance, backward credit. |
| `knowledge.py`, `reputation.py` | Belief propagation, and deeds propagated as standing. |
| `merchant.py`, `interventions.py` | The edge negotiation and the authored action library. |
| `game.py`, `view_text.py`, `view_play.py` | Three bodies over one brain. |
| `check.py`, `regression.py`, `golden.json` | The foundation gate and the locked baseline. |

Detailed docs: `AGENTS.md` (how to work here), `DESIGN.md` (design north star), `SCENARIOS.md` (adding worlds), `NOTES-progress.md`, `docs/`.

## Provenance

Developed September–October 2026 in an earlier prototype repository and imported here as a clean tree, so this project owns its own root commit. Development history from this point lives in this repository.
