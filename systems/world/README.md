# World layer

**State: the frontier.** This is the least-built layer and where the hard design now goes.

## The claim

The Contribution Index answers *how much was that worth* and *did the player cause it*. Those are solved. The unsolved half is the other two questions:

1. **Did the player actually resolve a problem?**
2. **What was the problem?**

Answering those requires a general world-state model: typed, located **situations** — Needs or Problems — each with a **severity** the simulation tracks and updates. Wood scarcity is one instance. A drought, a missing mill, poisoned food near a war are others.

> **The goal: problems are data, not code.** Every time a scenario becomes a special case inside the Index, the calculator has been mistaken for the game.

## What exists

A data-defined need registry already makes the Index universal — it prices any registered need with no per-scenario scoring code, and seven worlds run as pure data to prove it. Resources, cyclical drivers, needs, market models, population and capital goods are all scenario entries rather than branches.

That is the economic half of a world model. What is missing is the general one.

## What this layer still needs

- **Typed problems** beyond resource scarcity — infrastructure gaps, health, political instability, blocked trade, contaminated supply.
- **Location.** Problems are *somewhere*. Severity should vary by place, and distance should matter to both relief and awareness.
- **Problem lifecycle** — how situations arise, worsen, resolve, recur, and how the simulation decides severity without authored scripting.
- **Infrastructure as world state.** A road, mill, irrigation channel, railway or sanitation network must change what people can do and how the economy develops — not pay out once and vanish into a quest log.
- **The canon-event seam.** Calendar events happen regardless of the player and must be able to create and clear problems the Index can then price.
- **Continental variation.** Five continents with different physics will not share one problem taxonomy wholesale.

## Design constraints

- The simulation is **deliberately more controllable than the real world**. Rules, scarcity, geography, institutional power and limited information create the boundaries. Simplify on purpose while keeping enough causal structure that actions have believable consequences.
- **No story-on-demand.** The engine cannot invent assets and code at runtime. Enumerate the things a modern mind would plausibly do and make each a precondition-gated feature. Some will be missed; that is accepted.
- **Consequences outlive the action.** A road reduces travel time, enables trade, alters settlement growth, changes military logistics, and changes which places matter. The value of a project lies substantially in what it causes downstream — which is the Index's claim, expressed as level design.
