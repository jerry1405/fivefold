# Knowledge layer — NPC knowledge architecture

**State:** a working implementation lives inside [`../accounting/`](../accounting/) (`knowledge.py`, `reputation.py`) and runs every tick. This directory is where it gets extracted into a layer of its own and extended from an economic belief model into a general one.

## The claim

**No character gets the world's database.** What a person knows depends on role, geographic region, occupation, narrative importance, knowledge tier, memory, and how far the world has progressed.

- A **king** knows central politics, regional conditions, major events.
- A **scholar** knows less general politics and far more of one domain.
- A **villager** knows local events and local relationships, and little of distant affairs.
- A **fisherman** knows the water, his trade, and what he personally remembers.

This is a **world-simulation rule, not a dialogue trick.** It gives information ownership, accessibility, relevance, hierarchy and temporal state. It is also the reason the world holds together: the Contribution Index depends on characters acting on what they can observe rather than on what is true.

## The architecture

### 1. The gate is the view, never an instruction

Before any character speaks, a knowledge-distribution layer assembles a **view** specific to that character — selecting from the world state by role, region, occupation, story importance, tier and memory.

> **The rule: privileged fields are never sent.** The gate is enforced by what goes into the view, not by asking a model to forget. A character cannot leak what was never given to them, and no amount of clever talk can extract it.

This is what makes the edge safe. A model handed a deliberately partial projection can be argued with, manipulated, even jailbroken — and still cannot reveal a fact it does not have.

### 2. Propagation

Information travels through a social graph with **delay, per-hop fidelity loss, and echo caps**. A rumour arrives late, arrives incomplete, or arrives distorted. A hundred people repeating one rumour is not a hundred witnesses — corroboration requires distinct roots, not volume.

**A false claim can still move markets.** This is implemented and deliberate.

### 3. Memory that disagrees with the world

Characters forget. Beliefs go stale. **Character memory and world state are allowed to diverge** — someone may sincerely believe a thing that stopped being true a season ago, and act on it. This is a feature of the simulation, not drift to be corrected.

### 4. Reputation is this system, pointed at people

Standing is not a separate mechanic. It is **deeds propagated through the same social graph that carries scarcity rumours**, keyed by subject agent rather than by resource. `standing = contribution × reach`, where reach is the fraction of the population that has heard of you.

Two consequences worth stating plainly:

- A newcomer who did something remarkable that nobody has heard of yet is still unproven. Doors open as word travels.
- **Reputation can lag the truth and can never exceed it.** The value comes from a deed the simulation recorded; only its *reach* propagates. Forging a reputation through the gossip network is structurally impossible.

> That last property is the general principle this layer is built on: **propagate reach, never value.**

### 5. Knowledge is an economic resource

Information changes what an agent can understand, predict and accomplish — anticipate a shortage, discover a method, coordinate work, solve a problem. It is the bridge between the world and the later Knowledge Pool.

Only the player sees the Accountant's fair-value channel. That asymmetry is the **isekai information edge**, and no character ever receives it.

## Dialogue tiers

| Tier | What it is | Cost | Used for |
|---|---|---|---|
| **1 — belief to line** | Held belief state rendered into words by authored templates. Deterministic, reproducible, no model call. | Free | The large majority of characters |
| **2 — live model at the edge** | A real negotiation, persuasion or judgement that gates an outcome. | Expensive, bounded, flag-gated | The few interactions where talk actually decides something |

Both already exist in the accounting layer and were built separately; naming them as one architecture is the point of this section. **Tier 1 stays the default.** A populated world where every character is a live model call is a cost and latency problem, not a design — and the one commercial precedent at this scale shipped live dialogue on ambient characters only and spent its launch week narrowing them further.

## Work to do

- **Extract** the propagation engine out of the accounting layer into this one, without disturbing the golden master.
- **Generalise claim kinds** beyond scarcity and deeds — political facts, rumours of war, discoveries, lies with an author.
- **Knowledge tiers as data**, so a scholar's domain depth is a scenario entry rather than code.
- **Regional and continental gating.** Before the Line fails, a Continent One villager's ignorance of Continent Three is a fact about the world, not a database limitation. After it fails, this layer becomes the medium through which five peoples learn the others exist — the convergence happens *here*.
- **Forgetting curves** and the conditions under which a stale belief is corrected.

## Open

- How propagation weight, fidelity, social distance, memory and misinformation are calculated in the general case.
- **How a player can tell which characters are live.** Nothing specifies this yet, and in the one public precedent, jailbreaking clustered exactly where the affordance was unclear — people probe boundaries they cannot see. Decide it deliberately rather than discovering it in public.
