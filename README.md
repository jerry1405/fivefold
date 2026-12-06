# Fivefold

**An isekai game.** You are dropped into another world — one that was already running, and that will carry on running whether or not you do anything about it.

> *Here's a world. Here's a life. What are you going to do with it?*

---

## What this is

The question the whole project exists to answer is a simple one, and most isekai stories skip it by making you the chosen one:

> **If you were dropped into another world tomorrow, what would your life actually look like?**

Not what would the prophecy say about you. What would you *do* — with the family you happened to be born into, the skills you happened to have, the money you didn't have, and a world that has its own problems and no particular interest in yours.

So you describe who you want to be, in your own words — *the son of a fisherman in a country whose economy is failing* — and the world puts you there. From that point nothing is prescribed. Become a merchant. Become a cook. Pick up a sword, or cast, or carry both. There are no classes to be locked into; "class" here is just a word people use about themselves.

Most RPGs hand you a world that waits for you. This one doesn't. People know only what they could plausibly know. Markets respond to scarcity. Political authority genuinely constrains what a given person can do. Canon events arrive on a calendar whether or not you are standing there. Infrastructure built in one run changes what is possible in the next.

And because it is a real simulation rather than a story engine, it can answer the question for more than one person. **What would *you* do, dropped into this world? What would someone else do?** Different people, same world, measurably different lives. That is the experiment.

Underneath the fiction sits the mechanism that makes it measurable: **what is a contribution actually worth?** Two people cut the same quantity of wood. A conventional game pays them the same. This one asks what that wood is worth given the state of the world right now — whether it relieved a shortage, whether it would have happened anyway, and whether anyone noticed. An **AI Accountant** watches the whole economy and rewards realised effect rather than activity.

One honest constraint, stated up front: a game cannot generate story on demand, and this one does not pretend to. The world is authored, deeply and deliberately, and your freedom is freedom of action inside it rather than freedom to invent it. That limit is the price of the world being coherent enough to answer the question at all.

---

## The world

Ten thousand years ago the world ran on a **class system**. Everyone was assigned a class, classes were unequal, and so the strong preyed on the weak — not through bad law or bad culture, but because unfairness was a property of reality itself.

One man found an artifact that could rewrite the laws of the world. It has a price: whatever you remove is replaced by something *equivalent*, and you do not get to know what until it exists.

Rather than gamble one unknown replacement across the whole world, he **split it into five**. Five continents, sealed behind a boundary nobody can cross, each handed a different system in place of class:

| | System | What it means to live there |
|---|---|---|
| **One** | Night and light | Monsters own the dark, and they can only see you if you see them first. Holy light repels them — and the people who control the light control who survives. |
| **Two** | Time | Time itself is a power. A sixteen-year-old king arrives twenty years in his own future and meets his son. |
| **Three** | Belief | Declare a legend convincingly enough, with the right object in hand, and reality complies. |
| **Four** | Evolution | A chimera governs how life develops. It believes the human form is evolution's endpoint, and it has been becoming one for a very long time. |
| **Five** | No system at all | Class abolished. Anyone can wield magic. Anyone can wield martial arts. The reformer's success case. |

All five run on the same underlying energy, shaped five different ways — which is why, when the seal eventually breaks, they translate into one another rather than contradicting. Belief resolves into raw magic. The grammars differ; the language is one.

The seal breaks because the chimera outgrew the rules that contained it.

**Your starting life decides which continent you wake up on.** You play roughly a dozen hours inside one system, knowing nothing of the other four. Then the Line fails, the world becomes one for the first time in ten millennia, and you can walk into four storylines that were running the whole time without you.

Play again as someone else and you arrive knowing things your new character has no business knowing. That gap is not a bug to be patched. It is the point.

---

## Who you play

Anyone.

The cast is authored in three tiers. A handful of **pillars** carry the main plot — the characters whose decisions move world history. Behind them sit **ten to fifteen further characters** who matter a great deal without headlining. And beyond those is everyone else alive in the world.

**The player may be any of them, or none of them.** Take a pillar and live the arc that was written for them. Take one of the fifteen. Or describe someone the world has never heard of and be them instead.

Main character, side character, mob — those are labels the writers use to keep track of who is who. They are not rules. A fisherman's son and a crown prince can walk into the same event, and the world will not stop the fisherman's son from mattering. The difference is only that the world carries on without him if he does nothing, and it would have carried on without the prince too.

## How we're building it

A strict separation between the simulation and everything that renders it:

```
SimCore  ←  GameSession  ←  a View
 the sim      the rules      the skin
```

Engine-agnostic Python core first; Unreal Engine 5 later as just another View. The core already runs headless, in a terminal, and in a 2D pygame body — three bodies, one brain, proving the wall holds.

**Seven principles that are not up for negotiation:**

1. **The wall.** Every action passes through one engine-agnostic contract.
2. **The contract is frozen** and additive-only.
3. **The golden master stays byte-identical.** Every change is checked against a locked baseline.
4. **New mechanics are flag-gated off** by default.
5. **Determinism.** The simulation is seeded and byte-reproducible.
6. **The LLM lives only at the edges** — dialogue, negotiation, proposing changes. It never holds quantitative state and never mutates world truth.
7. **The authored causal model is load-bearing.** The model proposes; the simulation validates.

One command decides whether the foundation still holds, and it runs before and after every change.

### Why an LLM is nowhere near the simulation

Plenty of projects have discovered the hard way what happens when a language model is allowed to decide what is true. Here it can't. It writes dialogue and proposes terms; the simulation independently re-checks every precondition and owns every number. A model that has been talked into something cannot talk the world into it.

---

## Repository map

This is a monorepo. Each layer is a separate concern with its own README, status and open questions.

```
docs/              The master archive — the whole world and programme in one document
narrative/
  canon/           Canon events, the calendar, determination states
  continents/      One folder per continent: system, storyline, characters
systems/
  world/           World state, typed problems, severity
  knowledge/       NPC knowledge gating, propagation, distortion, memory
  accounting/      The Contribution Index and the AI Accountant  ← implemented
  economy/         Validated contribution to reward and leverage
  governance/      Audit, exceptional cases, rule change
  ledger/          Transactions, ownership, contribution history
```

**Start with [`docs/master-archive.md`](docs/master-archive.md).** It is the single source of truth: the cosmology, all five continents, the economic model, the research programme, the build state, and every open question, with each claim tagged as settled, drafted or undecided.

---

## Status

| Layer | State |
|---|---|
| **Accounting** | **Working.** Seven simulated worlds run as pure data, a frozen contract, a locked golden master, reputation as propagated deeds, and a live negotiation agent at the edge. |
| **Knowledge** | Propagation, fidelity loss and echo caps implemented inside the accounting layer. Awaiting extraction into its own layer. |
| **World** | Problems are data; the general world-state model is the live frontier. |
| **Narrative** | Cosmology and five continents settled. Canon calendar, determination states and the player's relationship to the five protagonists still open. |
| **Economy / Governance / Ledger** | Specified, not built. |

The engineering is currently ahead of the design, which is an unusual place to be and is stated here deliberately rather than hidden.

---

## License

**All rights reserved.** This is not open source and no permission is granted to use, copy, modify or distribute any part of it. See [LICENSE](LICENSE).
