# The World, the Game, and the Accountant

**Master Archive — Version 1.2**

*A consolidated record of the world, its cosmology, its five continents and their stories, the Contribution Index, the AI Accountant, and the Olam framework.*

---

## How to read this document

This archive supersedes *Video_Game_World_Master_Archive_v0.1* (4 December 2026). That version was assembled from recovered conversation fragments and was deliberately conservative: it recorded the five story concepts as loose, possibly unrelated material and listed the world's history as an unfilled gap. Both of those have since been resolved by the author directly, and this version is built around that resolution.

It is deliberately broader than a conventional game-design document. It records three things at once:

- **the game as an experience** — what a player does, and what it feels like to be dropped into this world;
- **the world as a simulation** — the systems that keep running whether or not anyone is watching;
- **the research programme underneath** — contribution, valuation, incentives, and how agents learn.

### Status conventions

Every substantive claim carries one of these:

| Tag | Meaning |
|---|---|
| **[CANON]** | Established by the author. Treat as fixed unless the author changes it. |
| **[DRAFT]** | Written material or a worked-out concept that is not yet locked. Subject to revision. |
| **[OPEN]** | A genuine undecided question. Not an oversight — a decision still to be taken. |

Passages marked **Editorial note** are analysis and observation, not canon. They are the compiler's reading of the material and carry no authority. They are included because several of them identify structural connections that are load-bearing, but any of them can be discarded without affecting the world.

### Contents

**Part One — The Project**
1. The central thesis
2. The research hypothesis
3. Why a game

**Part Two — Cosmology: the Partition**
4. The Class Era
5. The Artifact and the law of equivalent replacement
6. The Partition and the Line
7. One energy, five grammars
8. The Chimera and the breaking of the seal
9. After the break
10. The uneven ledger

**Part Three — The Five Continents**
11. Overview
12. Continent One — the Night
13. Continent Two — Time
14. Continent Three — Belief
15. Continent Four — Evolution
16. Continent Five — the Classless World

**Part Four — The Player**
17. Entry
18. Starting lives
19. Canon events and routes
20. The opening arc
21. Convergence
22. The second playthrough
23. The player among five protagonists

**Part Five — The World as a Living System**

**Part Six — Knowledge**

**Part Seven — Contribution and the Accountant**

**Part Eight — The Olam Framework**

**Part Nine — Implementation State**

**Part Ten — Design Principles**

**Part Eleven — Open Questions**

**Appendices** — terminology, sources, changelog

---

# Part One — The Project

## 1. The central thesis

**[CANON]** **This is an isekai game**, and that is the project's essence rather than its genre label. The question it exists to answer is the one most isekai stories avoid by making the arrival a chosen one:

> **If you were dropped into another world tomorrow, what would your life actually look like?**

Not what the prophecy says about you — what you would *do*, with the family you happened to be born into, the skills you happened to have, the money you didn't have, and a world that has its own problems and no particular interest in yours.

And because the world is a real simulation rather than a story engine, the question can be asked of more than one person. Different people, dropped into the same world, living measurably different lives: **that comparison is the experiment.** It is also the point at which the game purpose and the research purpose below stop being two things.

**[CANON]** The ambition is therefore not a fantasy RPG with AI-generated dialogue. It is a world whose systems continue to operate coherently beyond the player's attention. People have limited knowledge. Economies respond to supply, demand and scarcity. Political authority constrains what different characters can do. Events unfold on a calendar. Infrastructure changes what is possible for later generations. The player enters an already-functioning world rather than a blank stage waiting for them.

The player-facing question is **"Who do you want to be?"** The fantasy on offer is not that the player is automatically the chosen one. It is that the player receives a particular life, position and set of constraints, and then decides what to do with them.

Expressed more bluntly, and preserved from earlier discussion because it captures the tone: *"Here's a world. Here's a life. What are you going to do with it?"*

### 1.1 Two purposes, deliberately held together

**[CANON]**

- **The game purpose.** Create an engaging, reactive, historically grounded fantasy world in which social position, knowledge, resources, relationships and player decisions genuinely matter.
- **The experimental purpose.** Use a controllable virtual environment to study behaviour, incentives, contribution, valuation, and the processes by which agents learn.

These reinforce each other rather than competing. The game supplies a world with measurable states and consequences. The underlying systems make that world more believable while also creating a testbed for economic and AI research.

## 2. The research hypothesis

**[CANON]** The project begins from dissatisfaction with AI systems that learn to predict outcomes without necessarily understanding the *process* that transforms an input into an output. The hypothesis is that learning the process behind a change may be more valuable than memorising the final result.

The proposed training signal: give an agent an initial state and a resulting state, then ask it to infer what happened in between — what action or decision transformed one into the other, and why.

### 2.1 The player–environment–Accountant loop

**[CANON]**

1. An agent or player enters an initial environment.
2. The player takes an action that changes the environment.
3. The action produces an observable output or new state.
4. The AI Accountant evaluates the action and assigns a reward.
5. The system observes whether the player repeats, changes or abandons the action.
6. The Accountant treats that response as evidence about whether its reward was appropriate — while considering alternative explanations.

The intuition is that **repetition carries information**. If a player repeats an action, the reward may have been sufficient, or the action may be attractive for other reasons. If they do not repeat it, the system has to investigate whether the reward was inadequate, misaligned, or whether something else changed.

**[OPEN]** The precise method for distinguishing repetition caused by a reward from repetition caused by other incentives or circumstances is not yet specified. This is the central methodological problem of the research programme.

## 3. Why a game

**[CANON]** A game provides a controlled testbed. The developer defines the physics, resources, rules, state transitions and available actions. The environment can be inspected at any moment, which makes it possible to measure what changed and to test hypotheses about why an agent acted.

The ambition has been described as a constrained or "mini Laplace's demon": a system that knows the rules and state of a small world well enough to study how agents behave inside it. The interesting unknown is not physical prediction but **human decision-making under different incentives, degrees of freedom and governance structures**.

**[CANON]** The small simulation is explicitly a toy version of a much larger experiment. If the architecture can learn to evaluate actions and infer processes in a constrained environment, it might later be adapted to real-world data and more complex domains.

### 3.1 Longer-range speculation

**[DRAFT]** Process-learning capability, combined with a growing pool of human knowledge and more efficient computation, has been discussed as a possible contributor to increasingly general AI capability — including the suggestion that an advanced system might initially benefit more from learning *alongside* human contributors than from competing with them. These are long-range hypotheses and are recorded as part of the project's intellectual history, not as established outcomes.
---

# Part Two — Cosmology: the Partition

This part is the foundation of the world's history and was established by the author in December 2026. It replaces the v0.1 archive's open question *"what is the definitive historical timeline?"* at its deepest level, and it explains why the five continents operate under incompatible rules.

## 4. The Class Era

**[CANON]** For the greater part of its history — the period before the partition, roughly ten thousand years before the present day — the world ran on a **class system**.

**[CANON]** Every person took a class at a **selection ceremony at the age of ten**. They chose — but only from the options they were offered, and *which options you were offered* is where the inequality lived. Most received the basic set (swordsman, archer, magician, assassin, cook, blacksmith, alchemist, tank, spear, claymore). Some were offered rarer options (saint, black mage, tamer, knight, paladin, strategist, bard, spirit summoner). A very few were offered rarer ones still (magic swordsman, the rarest of all; sage, mystic artist, berserker, sword saint, necromancer). And a handful were **born with** a class and given no choice at all.

### 4.1 The gradient

The mechanism is the important part, and it is subtler than a prohibition:

> **Each class had its own method of earning experience.** A swordsman progressed by cutting things — a little for wood, more for a monster. Act outside your class and the system did not stop you. It simply paid you nothing.

Nobody was forbidden anything. A swordsman could cast; he would just never get anywhere doing it. Within a generation the culture had converted that gradient into common sense — *it isn't worth it* — and people policed the boundary themselves. The cage had no bars. It had an incentive curve, which works better and costs nothing to enforce.

Beyond progression, a class carried skills, perks, affinity with certain magic items, and a class-specific stat. Each let its holder manifest one weapon of its type at a time. And — the part with real menace — **a class influenced its holder's personality and behaviour, and their physique was subject to change because of it.** The class did not only constrain what was worth doing; it reshaped the person toward itself.

**[CANON]** The consequence was structural, not merely social. Those with stronger classes preyed on those with weaker ones, and injustice was not a failure of law or culture that better institutions might correct. It was a property of the rules of reality.

In this era the continents were freely traversable. There was one world, one system, and one hierarchy.

### 4.2 The god forsaken

**[CANON]** One class was born with and never chosen. It manifested **a single rod that became any weapon** — shield, spear, bow, sword — which in practice was instant class-switching, with access to each imitated class's skills once acquired.

Its price was total: no perks, and no benefit from the perks of any class it imitated; no class-specific stat; every imitated class starting from zero where a true practitioner would start well ahead; and **no known way to earn experience at all**. In a world where your class decided whether you lived, the best a god-forsaken could do was imitate. Hence the name.

> **Editorial note.** The Class Era is the exact inverse of the Contribution Index. It was a world that priced **who you were** rather than **what you achieved** — the same act, the same result, a different reward, decided by an identity assigned in childhood. The AI Accountant exists to do precisely the opposite. The reformer was not only abolishing unfairness; he was trying to make a world that paid for what you actually did.

**[OPEN]** What determined which options a person was offered, and whether the mechanism behind it still exists. If something was doing the assigning, the Artifact overwrote its *output* and not necessarily the thing itself. The prequel material establishes that a higher being authored at least some of the world's rules (see [`../narrative/prequel/`](../narrative/prequel/)), which sharpens the question rather than settling it.

## 5. The Artifact and the law of equivalent replacement

**[CANON]** One human recognised the class system for what it was and set out to change it. He obtained an **ancient artifact capable of rewriting the laws of the world itself**.

The Artifact exacts a price, and the price is the most important rule in the cosmology:

> **Whatever you remove is replaced by something equivalent — and you do not get to know what the replacement is, or whether it will be worse, equal, or better, until it exists.**

The exchange is reliable in magnitude and opaque in content. The Artifact does not negotiate, explain, or preview. A wish is a commitment made under genuine uncertainty about its own consequences.

> **Editorial note.** This is the Contribution Index's central problem, placed at the root of the world's history. The Index exists to answer *"how much was that action actually worth?"* — a question that cannot be answered at the moment of acting, only after the downstream effects play out. The founding act of this world is a decision of exactly that kind, taken by an agent who could measure his intent but not his impact. The fiction and the economic model are not two projects that happen to share a setting; the same preoccupation generated both.

## 6. The Partition and the Line

**[CANON]** The reformer could have asked the Artifact to abolish the class system outright. He did not. Because he knew of five continents, he chose not to gamble a single unknown replacement across the whole world. Instead he wished for the world to be **partitioned into five parts along the continents**, each part to receive a system *other than* the class system.

Two things followed.

**The spatial seal.** The five continents were made spatially separate. A boundary was established that cannot be crossed — referred to provisionally as **the Line of No End**. This is not a hazard, a distance or a political border. Passage beyond it is simply not possible. **[OPEN]** The name is provisional.

**Five new systems.** Within each partition, the laws of the world differ. The Artifact generated a distinct system per continent to stand in place of the class system.

> **Editorial note.** The founding act of the world is a hedge. Facing five unknown-value outcomes, the reformer diversified rather than concentrating his exposure — accepting five smaller unknown results instead of one large one. The economic logic that runs through the whole project is present in its creation myth.

## 7. One energy, five grammars

**[CANON]** Beneath all five systems lies the same thing. Before the class system existed there was a **universal energy**. The class system was one way of shaping that energy; the Artifact simply reshaped it into five different forms, one per continent.

This is the single most important mechanical fact about the setting:

> **The five systems are not five different powers. They are one power with five grammars.**

The consequence is that the systems are mutually *translatable* rather than mutually exclusive. When they meet, one resolves into the terms of the other. The author's worked example: after the seal breaks, a person who believes strongly enough that they can summon a fireball will find that belief translating into base raw magic. Belief does not override magic; it routes into it.

**[CANON]** Continent One is the partial exception. Its system includes **light as a genuinely distinct kind of power**, not merely another dialect of the common energy. Every other continent's system is the same underlying structure differently expressed.

> **Editorial note.** This single rule resolves the problem that would otherwise make free traversal incoherent. The question "does my power still work on another continent?" has a consistent answer — yes, transcoded — instead of needing a special case per border. It also gives the convergence act a genuine discovery to make: the five peoples each believe their system is *the* system, and all five are dialects.

## 8. The Chimera and the breaking of the seal

**[CANON]** Continent Four's system placed the world's evolution under the governance of a **chimera** — a being that determines how life develops.

The chimera held a conviction: that **the human form is the perfect endpoint of evolution**. Acting on it, the chimera evolved continuously towards that form. At one stage in that progression it took the shape of a **Demon King**.

**[CANON]** This is the Demon King that Alan's hero party defeated. They believed they had killed the world's great enemy. They had interrupted an intermediate stage of something still becoming.

**[CANON]** The chimera continued to evolve, and eventually **evolved beyond the rules of the world itself**. That is what broke the partition. The Line failed not because anyone solved it, negotiated it or crossed it, but because a being outgrew the ruleset that contained it.

The timing is deliberate: the seal breaks **before** the victorious nations can finish sliding back into mutual self-interest after the Demon King's defeat. The post-war political unravelling is interrupted by the discovery that there are four other worlds.

**[CANON]** It is after the break that the five storylines connect, and that the cause is discovered: the chimera broke the barrier.

## 9. After the break

**[CANON]** With the partition gone, the systems mix. Because they are dialects of one energy, the result is translation rather than contradiction — belief expressing itself as raw magic, and so on. The world becomes a place where a practitioner's native grammar is one option among five.

**[OPEN]** The full consequences of mixing are undetermined. Specific undecided questions:

- Can a native of one continent learn another continent's grammar, or only have their own transcoded?
- Does the night curse of Continent One travel with its territory, or does it begin to spread, or begin to lift?
- Does Divine Resonance accrue to a foreigner who witnesses creation on Continent One?
- Does time-power function outside Continent Two?

**[OPEN] — and significant.** The partition *was* the wish. If the partition has been broken by something outside the rules, does the rest of the rewrite still hold — or is the equivalent exchange beginning to unwind, with the class system returning? This is unresolved, and it is the most consequential open question in the cosmology: it determines whether the convergence is a reunion or an emergency, and it is the most natural thing for all five continents' protagonists to find themselves on the same side of.

## 10. The uneven ledger

> **Editorial note.** This section is entirely analysis. It is included because it identifies a theme the material already supports strongly.
>
> The Artifact's exchange was equivalent in total and radically unequal in distribution. Five continents paid one price between them, and they did not pay equal shares.
>
> Continent Five received what the reformer actually wanted: class abolished, anyone able to wield magic or martial arts, capability no longer assigned at birth. Continent One received a plague that took the night, cost it the stars, and made survival conditional on not looking.
>
> Worse, on Continent One the original injustice *reconstituted itself*. The Light Cartel hoards access to protective light; safety becomes a function of birth and wealth; the strong prey on the weak again — no longer through assigned class but through artificial scarcity of a life-critical good. The reformer's intervention failed most completely at precisely the thing it was meant to fix.
>
> And for ten thousand years neither continent could know the other existed, so neither could compare. When the seal breaks, Continent One meets the continent that drew the good outcome. That is the convergence's emotional centre, and it requires no villain to be in the room.
>
> It also connects directly to the economic layer: hoarding a cornered stock during scarcity is already the adversarial case the Accountant polices with a holding fee. The Light Cartel is that exploit, dramatised.
---

# Part Three — The Five Continents

## 11. Overview

**[CANON]** Each continent runs a different replacement system and hosts its own storyline, with its own protagonist and its own canon. Until the seal breaks, none of them knows the others exist.

| # | System | Storyline | Protagonist |
|---|---|---|---|
| One | Night and light — light is a distinct power; monsters hold the dark | *The Conquest of Night* | The boy who refused to close his eyes |
| Two | Time as a power | *The Labyrinth Breach* | Prince Albert, and Arthur |
| Three | Belief — believed strongly enough, a thing becomes real | *Working Compilation 01* — Legend Creation | The transferred prince |
| Four | Evolution, governed by the chimera | *House Blue* | Jeremiah "Jay" Blue |
| Five | Classless magic and martial arts — anyone may wield anything | *The Prideful Prince*; *The Battle Royale* | The third prince; the Marquis's son |

**[OPEN]** Whether the five storylines run concurrently on a shared calendar, or at different points in their continents' separate histories, is undecided. Because each partition is sealed, each has had its own timeline for ten thousand years; the seal breaking is therefore a global synchronisation event, and what it synchronises needs deciding.

> **Editorial note.** The systems are distributed with a pleasing symmetry that is worth preserving deliberately: two continents received a *medium* of power (light, time), two received a *mechanism* of power (belief, evolution), and one received the *absence of a distribution rule* (classless). Continent Five is the control group.

---

## 12. Continent One — the Night

### *The Conquest of Night*

**[DRAFT]** Genre: dark fantasy, mythological fantasy, theological fantasy. Primary inspirations: biblical mythology, the Book of Enoch, Abrahamic tradition, classical demonology, Nephilim mythology.

### 12.1 The condition

The continent exists in a fallen state resembling the ancient days described in the Book of Enoch — fallen angels, giants and primordial monsters abroad in the world. Humanity has adapted to a single fundamental restriction: **after nightfall, monsters roam**, and civilisation has organised itself around surviving the night rather than contesting it.

Humanity possesses magic, mystical knowledge and medieval technology. It has never killed a giant at night.

### 12.2 The Law of Perception

The governing rule, and the continent's best invention:

> **A monster can perceive and act upon a human only if that human sees it. And a human can be seen only if they see first.**

Looking is consent. Humans survive the night by staying indoors with their eyes shut and never making visual contact with anything outside. The rule is embedded so deeply in culture that children are taught from infancy never to open their eyes after dark.

### 12.3 The defensive light

Humanity relies on **magical crystals** that emit a holy light capable of repelling nighttime creatures. Crystals are installed through towns and cities, positioned to cover as many buildings as possible. Within the light, monsters cannot approach.

Protection is not universal. The quantity, placement and quality of crystals determine how much of a settlement is actually covered — which makes safety a distributable, hoardable commodity.

**[OPEN]** The crystals' origin. The Church discovered them, but whether they are remnants of a divine creation, fragments of something pre-fall, instruments designed as weapons, or an inheritance rather than an invention, is undecided. The Church may know more than it says.

### 12.4 Day and night

Giants can be killed in daylight; there are documented instances. After nightfall their strength increases dramatically and no human has ever killed one. Humanity has therefore accumulated enormous fear and very little knowledge.

**[OPEN]** Why night differs. Candidate explanations under consideration: night weakens the boundaries of physical reality; giants are partly spiritual beings; darkness is a separate supernatural domain rather than an absence of light; the night belonged to fallen beings after humanity lost something; humanity once ruled both day and night.

### 12.5 The monster hierarchy

**The Watcher Giants.** Higher-order entities that oversee cities and towns from strategic vantage points, functioning as reconnaissance hubs.

**The telepathic network.** Watchers maintain telepathic contact with the brute giants in the streets. **Regular giants cannot attack a human until given permission.** The Watcher observes, identifies a human who has broken the observation rule, and transmits that information to the creatures who can act on it.

**The flaw.** Holy light is a hard signal barrier. A giant completely encircled by it cannot receive the Watcher's transmission — the light functions as a jammer. This discovery is what eventually makes giants killable at night.

Potential members of the wider hierarchy: fallen angels, Watchers, giants, Paimon, dragons, Leviathan, and the seventy-two demons of the Ars Goetia.

### 12.6 The political order

**The slums.** Poor districts have little or no crystal coverage. Their residents survive in pitch-black boarded rooms with their eyes shut, and a minor accident can kill them.

**The nobility.** Wealthy estates have complete 360-degree coverage, every inch lit. They live comfortably at any hour. The wealthy effectively inherit both day and night; the poor remain prisoners of darkness.

**The Light Cartel.** Long ago a secret international circle of elite nobles made a pact with the highest-order supernatural beings — demonic rulers, fallen angels and others. In exchange for absolute political power and the ability to command giants to maintain their rule, the nobles agreed to keep humanity enslaved by the terror of the night. They deliberately restrict access to protection, and they permit Watcher Giants to occupy strategic positions in their own territories.

**The royalty.** Traditional monarchs retain symbolic and political authority but not ultimate leverage. The cartel controls the resources, alliances and supernatural relationships that sustain the order, and the crown is frequently obliged to comply.

**The Church.** Fundamentally decent — deliberately *not* the corrupt-clergy archetype. It discovered the crystals and carries the theological tradition around their use, with roots in early Abrahamic and Judaic tradition. There is corruption in its ranks as in any human institution, but its leadership sincerely wants to save humanity. It has the knowledge and the will to distribute protection fairly and lacks the political and economic leverage to do it.

**Moral register.** The antagonists are not cartoon villains. Many nobles are pragmatic, selfish politicians who do not enjoy others' suffering — they simply do not care enough about it to change the system. Characters from every background should be capable of growth, change and redemption.

### 12.7 Divine Resonance — the progression system

**[DRAFT]** Progression is spiritual and theological rather than purely martial.

**The purpose of the stars.** The stars are the ultimate expression of the Creator's beauty, design and majesty. Humanity was made in God's image, and the more it experiences and appreciates that design through nature, the closer it comes to its original state. The giants terrorise the night *precisely because* night is when the stars are visible. The darkness is therefore not only a physical restriction but a spiritual deprivation.

**The mechanism.** The more genuinely a character connects with God and experiences awe at creation, the stronger they innately become. This is not ritual or recitation; it concerns genuine connection, understanding, appreciation and spiritual alignment. By reconnecting with humanity's unfallen roots, individuals unlock greater divine power.

**The travel mechanic.** The protagonist grows stronger by travelling — exploring lands, witnessing natural wonders, encountering ancient miracles, visiting extraordinary battlefields. Each permanently raises his Divine Resonance. His journey is simultaneously an adventure, a spiritual progression and a physical reclamation of the world.

His stated motivation: *"We were created to conquer the stars and made in the image of our Creator."*

### 12.8 The inciting incident

The protagonist grows up rebellious and increasingly angry at the restriction. Why should people live freely by day and surrender their freedom by night? Why should mankind accept that monsters own half the world?

As a child he decides to challenge it. One night he deliberately keeps his eyes open and confronts a giant passing his bedroom window — and the crystal lighting his house malfunctions. He looks directly at the giant. It perceives him, turns, approaches, smashes through the window and reaches for him in his bed. The protective light reactivates at the last moment and violently repels it.

The incident becomes famous across the land. He becomes known as **"The Kid Who Rebelled Against the Night."**

### 12.9 Arc One — the first war against the night

**The rebel cell.** As an adolescent he joins an underground organisation led by an old noble who refuses to accept permanent submission. Together they begin investigating how to fight giants after dark.

**The cost of failure.** During a high-stakes encounter he makes an incorrect assumption about how giants operate. His gamble fails; he freezes; a giant lunges. The old noble saves his life and loses a leg doing it. With his mentor crippled, the protagonist becomes the only person able to execute their strategy.

**The tactical discovery.** Through that failure he works out the mechanics of the Watcher network — that holy light interrupts the transmission, and that regular giants have physical blind spots.

**The first kill.** He isolates a single brute giant and encircles it with portable crystal lanterns, severing its link to the Watcher. He exploits its blind spot, staying directly behind it, and wounds it heavily through agile combat. Once it is sufficiently injured he forces a piece of holy crystal into an open wound — concealed beforehand in dirt and mud to hide its light signature — and detonates it remotely. Holy light shards disperse through the creature's body and melt it from within. For the first time in recorded history, a giant dies at night.

**The liberation of the town.** Having proved it possible, the team builds a massive holy-light barrier around the stationary Watcher overseeing their town. Its link to the local network is cut; the regular giants can no longer receive permission to attack and are effectively disarmed. The team eliminates them systematically and reclaims the town. The Watcher itself is captured rather than killed, and imprisoned for future study.

**Humanity sees the stars.** The inhabitants emerge from their homes and look up. They see the Milky Way. An entire population experiences what previous generations could only imagine. This is the beginning of the war against the night.

### 12.10 Arc Two — the global odyssey

He begins travelling the continent, and his journey expands into a campaign against both the supernatural and political structures responsible.

**Exposing the cartel.** Territory by territory he uncovers the local nobles belonging to the international circle and exposes their agreements with demonic dukes and powerful entities. Different regions may have different arrangements — Paimon, dragons, Leviathan and others drawn from biblical and classical demonological tradition.

**The catalyst archetype.** He encounters legendary local heroes with extraordinary potential who have been broken by the system and have accepted hiding from the night. He does not fight their battles. He teaches them what he has discovered — blind spots, Watcher disruption — and leaves behind independent factions capable of reclaiming their own territory. His legacy spreads as method rather than as myth. Rather than becoming humanity's sole saviour, he makes people capable of saving themselves.

### 12.11 The Adam homunculus subplot

**[DRAFT]** During his travels he reaches a nation attempting to circumvent Divine Resonance through alchemy and artificial life.

**The motivation.** A faction of exceptionally intelligent scientists and alchemists has reached an existential crisis through intellectual honesty rather than through vice: **a finite being cannot approach an infinite being.** No length of life, quantity of knowledge, or number of rituals changes that. Their religious practice, fasting, law and scholarship cannot by themselves bridge the divide between humanity and its Creator. The realisation leaves them in profound despair and cosmic loneliness. They desperately want relationship with God and believe their own nature forbids it.

**The act of mimicry.** So they decide to imitate the Creator. Using the protagonist's pure Divine Resonance blueprint as the physical foundation, they attempt to construct an artificial human — named **Adam** — a flawless person who has never sinned and never lost humanity's original glory. They are not building a weapon. Their intention is far more tragic: they want to create an artificial child who can have the unmediated relationship with the Almighty that they cannot attain, and so approach the Creator through something of their own making.

**The failure.** They reproduce the physical design and cannot manufacture a soul capable of authentic free will and repentance. The artificial flesh becomes a hollow mirror. They have imitated the appearance of humanity and failed to recreate its essence. The experiment demonstrates the thing they feared: **the finite cannot build a bridge to the infinite from below. For such a bridge to exist, the Infinite must descend.**

**The messianic shadow.** The subplot is set in an era preceding the New Testament, and the failed Adam stands as a prophetic shadow of the coming Messiah — humanity cannot manufacture its own salvation; the answer is for the Son of God to descend, take away the sins of mankind, bridge the divide and crush the head of the serpent.

### 12.12 Themes

Rebellion against imposed limitation. Humanity's divine inheritance and what being made in the Creator's image means in a world reduced to hiding. The beauty of creation as a spiritual good. Freedom and inequality — the right to experience the world as a purchasable privilege. The finite and the infinite. Redemption available across all backgrounds. **Inspiration rather than dependence** — his greatest legacy is not the monsters he kills but the people he makes capable.

Working thematic statement: *Humanity was not created to spend its existence hiding from creation.*

### 12.13 Night culture

**[DRAFT]** Humanity would have built an entire culture around surviving the dark: parents teaching children to keep their eyes closed after sunset; nighttime prayers and rituals; songs sung in darkness to calm frightened children; superstitions about sounds outside; houses designed with boarded windows and interior barriers; sayings about lasting until sunrise; different survival customs by level of crystal access. The night shapes architecture, language, religion, childhood and ordinary behaviour.

**The stars as lost inheritance.** The stars occupy an almost mythical position. People know of them through scripture, stories, songs and illustrations, but few have safely seen one. Children draw stars they have never seen. Poets write about the heavens as something inaccessible. The first liberation therefore restores something humanity had forgotten it could have.

### 12.14 Signature images

The bedroom incident — a child staring through the window as a giant turns towards him and reaches in. The first nighttime kill. The first liberation — a whole town emerging to see the Milky Way. The global awakening — local heroes in different countries independently beginning to fight. The Adam experiment — brilliant people discovering that a body is not a soul.

---

## 13. Continent Two — Time

### *The Labyrinth Breach*

**[CANON]** Continent Two's replacement system makes **time itself a kind of power**. This is the system from which the Albert and Arthur storyline proceeds.

**[DRAFT]** Two chapters of prose exist in draft — the most developed written material in the project. Summary follows; the prose itself is the authority.

### 13.1 Setting and cast

The **Elaine Kingdom**, its **Royal Academy**, and the **Uzil Labyrinth**. The elite class of the Academy — its "toppers" — are on a prestigious field assignment to clear the labyrinth's top floor.

- **Prince Albert** — Crown Prince of Elaine. Steady, commands his classmates, strong combat instincts.
- **Erika** — high-ranking noble, one of the class's top elementalists. Dramatic, funny.
- **Julian** — stoic prodigy, buckler user.
- **The lead bodyguard** — Shadow Forces. Tracks the class from concealment; becomes the story's interpreter, and survives by flattering a volatile royal with great precision.
- **King Arthur Elaine** — Albert's father. Originally **Arthur Jermaine**, third prince of the **Jermaine Kingdom**. Entirely unfazed by anything.
- **Queen Eliza Elaine** — Albert's mother. "Eliza" is the nickname only Arthur uses.
- **Arthur, aged sixteen** — the intruder.

### 13.2 Chapter one — the breach

Space tears open in a brilliant, sickening emerald light and a hooded figure steps out, locking immediately onto Albert's magic signature. He attacks without waiting for an answer, moving faster than Albert's tracking magic can follow, descending from the ceiling with gravity behind a downward slash. Albert parries on instinct and his knees buckle under the weight of it. The stranger scatters the class — kicking Julian across the chamber, breaking through Erika's wall of fire on raw speed — and begins chanting in a magical language that is ancient, wild and nothing like the structured formulas taught at the Academy.

Five royal bodyguards drop from the rafters and fracture the incantation mid-cast, too late to nullify it. The corrupted mass of magic stabilises into an erratic orb and hurtles at the clustered students. Albert, realising the shields will shatter, abandons his own defence, channels everything into his blade, steps into the path and parries the spell upward. It tears through consecutive floors and shatters the dungeon roof, opening a view to the sky. Air pressure inverts; a gale clears the dust; and the stranger's hood is blown back.

He has Albert's face. Not a copy — rougher, sharper, more weathered, with an aggressive set to the jaw — but identical in height to the millimetre, with the same eye colour and a near-identical shade of hair. Both of them are armed, furious, and looking at themselves.

### 13.3 Chapter one, part two — the recognition

The intruder breaks the bodyguards' high-tier binding spell by letting raw unrefined magic overflow out of his pores until the chains dissolve like wax, and the released pressure forces the weaker students to their knees. He accuses Albert of being a cheap knock-off and promises to kill him for the crime of impersonation.

The lead bodyguard recognises the stance and the fighting style, throws his sword aside, and puts himself bodily between them to say what he has worked out: *this is His Majesty, King Arthur.*

The youth confirms his own name immediately and objects to the honorific — he has not been crowned, and he does not understand why anyone is calling the other boy "Highness" in his presence. He identifies the Shadow Forces by their crests, threatens the lot of them with execution for treason, threatens to have Eliza strip the Elaine nobles of their titles, and insults Albert's face. He names himself: **Arthur Jermaine, Third Prince of the Jermaine Kingdom**. He gives the date as the sixth day of the third month, the **178th year**.

It is the 198th.

### 13.4 Chapter one, parts three and four — the evidence

The bodyguard assembles the case. Arthur is physically a dead ringer for what the King looked like at Albert's age. His fighting style matches the historical accounts. And the decisive piece: **the magic crystal at his throat still glows blue.** After the war of the 180th year, every magic crystal on the continent stopped glowing blue and began glowing teal. His has not.

Arthur, hearing the date of that war, goes quiet and says only: *"So that went according to plan, I suppose."*

Albert asks him directly whether he is his father. Arthur confirms it on the evidence of their resonating magic signatures — which is why he felt Albert the moment he arrived, and why Albert was able to parry him. He then forgives everyone for attacking him, since the situation is unusual, and orders them to take him to the palace.

Told that nobody present can cast teleportation — this era uses static magic gates and magic rails — he is briefly incredulous that there is not a single spatial mage among them, confirms only that the palace has not moved in twenty years, and snaps his fingers. A high-level teleportation circle erupts under the entire group.

### 13.5 Chapter one, conclusion — the throne room

They arrive directly before the throne room, which is full: vassals, several students' parents, the Royal Knights, the Army Commander, and the King and Queen. The court responds to an unauthorised teleportation with military precision — every vassal in an attacking stance, swords at the intruder's throat, and Queen Eliza casting a binding spell that manifests as an airtight capsule of pure force.

King Arthur does not move from the throne.

The younger Arthur taps the inside of the capsule with one finger and it dissolves, and the released compressed mana detonates outward, knocking elite knights off their feet and snapping the royal mages' active spells. Only the strongest remain standing, swords driven into the marble to anchor themselves. The shockwave dissipates several feet before it reaches the throne. The King smiles and invites his son to finish explaining.

Eliza recognises the necklace. A silent confirmation passes between her and her husband, and the hostility leaves her face.

### 13.6 Chapter two — the two kings

The two Arthurs establish, within about thirty seconds, that they are both extremely handsome, and then get on with it. The younger does not remember what was happening immediately before he arrived — only a green light and then a matching magic signature. He reports that Albert survived him for forty-two seconds and parried a direct magical attack, and credits his older self for not slacking on the boy's training. (He was counting.)

He asks whether mages of the future have solved the manipulation of time and space. They have not; the King has never experienced time travel from his own side, which makes the boy the first of their line to do it.

They then discuss, in a completely casual register, whether the timeline is already doomed. The King's reasoning: since he is not disintegrating, knowledge taken or actions taken here will most likely spawn a new timeline rather than destroy this one — unless there is a catastrophic threshold, in which case passing it collapses this one entirely. The younger Arthur recalls a paper from his own era arguing time travel must be impossible because any alteration would prevent the travel from having happened — the butterfly effect. Neither of them is remotely troubled. Asked whether telling him everything about the future would push them closer to the threshold, the King agrees that it would, and says he would handle it. The younger Arthur agrees that he probably would.

Eliza, meanwhile, steps past the defensive line and puts her hand to the sixteen-year-old's cheek, and his arrogance evaporates entirely. She weeps — from sadness, joy, confusion, or all of it at once, which not even she can tell — and confirms to her husband that this really is him.

Albert asks the obvious question nobody else has: if the boy knew the timeline risk, why demand to be taken straight to the palace instead of hiding? The answer is characteristic: if anyone in this era has the solution, it is the older version of himself — and if a matured version of him does not know what is happening, it is hopeless anyway.

The Queen suggests breaking the assembly to let everyone calm down. The King dismisses the court, promising personally that no harm will come to the nation, and keeps behind only his immediate family and his teenage self.

### 13.7 Structural notes

**[OPEN]** Where the arc goes after chapter two. The pieces on the table: why Arthur was displaced, what caused the green light, the war of the 180th year and what "according to plan" means, the crystal colour change as a continent-wide event with a cause, and the threshold.

> **Editorial note.** The crystal colour shift is the most useful object in this draft. It dates a man to within a couple of years, it marks a continent-wide change in the behaviour of magic, and it is visible in a single glance. If the colour change is connected to the chimera's progress or to the Line's stability, Continent Two already contains physical evidence of the cosmology — twenty years before the seal breaks.

---

## 14. Continent Three — Belief

### *Working Compilation 01* — Legend Creation

**[CANON]** Continent Three's system is **belief**: believed strongly enough, a thing is willed into existence. This is the system the Legend Creation storyline sits inside.

**[DRAFT]** Format undecided. Developed as a general story concept without committing to novel, comic or game.

### 14.1 Premise

The protagonist finds himself inhabiting the body of a prince in a world with an established magical system, kingdoms, political structures, noble families, academies and individuals of extraordinary talent.

He possesses something the world does not have a category for: **he can create legends about himself and make the events described in those legends become real.**

Nobody understands this. No one in the world knows such a phenomenon is possible. To everyone else he is a prince who occasionally talks to himself, reciting apparent nonsense. When he succeeds the results are extraordinary. When he fails he looks ridiculous. He is, in the author's phrasing, either aura farming or embarrassing himself.

### 14.2 How magic works here

Magic is ordinary and naturally occurring, understood through established principles — tiers, types, degrees of talent, and limits on what individuals can do. People grow up with those principles the way we grow up with physics, and they no more expect to alter reality by declaration than we expect to manifest gravity in our hands by believing hard enough.

**Belief and legendary objects.** Crucially, belief already contributes to the power of objects in this world. Weapons with long histories and extraordinary reputations accumulate power through the stories attached to them; the more significant the legend, the greater the power. There is a real distinction between an ordinary magical object and one that has acquired legendary significance.

The protagonist's ability interacts with that principle from a completely different direction. He does not need centuries of history to establish a legend. He can author one.

### 14.3 The ability, and its limits

He recites events as though narrating the birth of a myth, describing something extraordinary that is about to happen. If the conditions hold, reality follows the legend.

1. **Genuine belief is necessary.** If he does not actually believe what he is declaring, it fails. He cannot escalate into absurdity and expect reality to accommodate him.
2. **Tools and weapons matter.** Initially he needs an appropriate object to anchor the legend. He cannot take an arbitrary object and declare an unrelated property — no endlessly pouring bucket, no object that turns walls to gold. An enchanted object with relevant capability can work if he genuinely believes in what it can do. The relationship between object, legend and belief is the mechanism.
3. **It is for significant events.** Not everyday convenience. He cannot declare dinner onto the table.
4. **Limited usage.** Initially once per week, which forces strategic choice.
5. **Progression.** The ability can eventually operate at enormous scale. **[OPEN]** The progression curve, additional conditions and eventual ceiling are unspecified.

### 14.4 Three worked legends

**The mountain and the damaged bow.** Travelling to another nation with a group of important characters, the party is ambushed by a large mercenary force positioned in the mountains. Carriages are destroyed and most weaponry is buried. He finds a damaged, rusty bow and recites: mana gathering along the bowstring, an arrow that passes through everything in its path. He aims at the mountain and releases. The mountain appears to have never existed. An unimpressive, broken weapon at the centre of an extraordinary event.

**The divided ocean.** At a school event on an island some eighty kilometres from the mainland, a massive attack puts the island in danger. Evacuation is impossible — the intervening ocean is full of monsters. He takes a staff from a young local boy, strikes the sand, and declares that the ocean shall part. Mana surges and the ocean divides into two walls of water, leaving a stable path across. **[OPEN]** The boy's involvement is intentional; his role in the arc is undecided.

**The floating city and the Sword of Destiny.** Much later, when he is far more powerful: a terrorist attack sends a floating city into a rapid descent. He picks up a twig from the ground, declares it his weapon of choice, names it **the Sword of Destiny**, and recites a legend in which a single downward slash erases the chaos and restores the city's levitation. He swings the twig. The city holds. A twig becomes the Sword of Destiny because of the legend built around it.

### 14.5 The original prince and the transfer

The body belonged to someone else. The **original prince** was a shut-in and an exceptionally curious man, and he was investigating **the laws of causality**. He conducted an experiment to understand them more deeply, and the knowledge he sought cost him his life — a price he paid willingly.

Immediately before dying, he used what he had learned to **rewrite the plot of the story**. His wish: that someone compatible, who was about to die, be transferred into his body. If he could not continue his own life, someone else could at least take over his role.

**The discrepancy.** On arrival the protagonist is force-fed a substantial quantity of information — fragmented memories and knowledge of the world, enough for the bare essentials. His memories of his previous life are incomplete; he knows he had one and cannot properly recall it. But he knows one thing for certain: **he was not about to die.** That contradicts the original prince's wish, which specifically sought someone who was. **[OPEN]** This is an intentional long-term mystery and its explanation is not established.

### 14.6 The first six months, and the change

He spends roughly six months adjusting — confused at first, gradually processing the information, learning the world, becoming accustomed to the identity. Then he decides to treat it as an opportunity to live a new life, and not merely to occupy the position but to become a responsible heir.

The difference is visible to everyone. The original prince had no interest in noble society or governance. The new one takes an active role in governing, suggests structural and administrative improvements, proposes infrastructure-level changes drawn from the modern world, avoids noble parties, spends his time on kingdom-building, and trains seriously. He inherits an excellent vessel: the original prince was already considered good talent, well suited to both magic and martial arts.

### 14.7 The kingdom and the academy

He is heir to a medium-sized kingdom; his parents are its king and queen, and they notice the change. They eventually suggest he attend **the academy** — situated in a neutral nation, renowned for hosting the greatest talents in the world, attended by nobles of almost every rank and nation.

The academy develops talent, brings together representatives of different nations, lets nobles form political and personal connections, and puts future influential figures in one place. The original prince was one of the few nobles who did not attend. This one accepts.

It matters structurally because it concentrates important characters and events. The protagonist begins recognising that certain events in the world's story carry particular significance, and that involvement in them yields influence. The academy is therefore not a school setting; it is a convergence point.

### 14.8 Plot structure

Arrival → adjustment → a new beginning as a responsible heir → the academy → the convergence of characters → branching arcs inside and outside the academy. **[OPEN]** The order and content of the later arcs.

### 14.9 Themes

Belief and reality. Legends and reputation — the world already knows stories can make objects significant; he takes the principle somewhere else entirely. Identity — occupying another person's body, position and responsibilities while establishing his own self. Causality and destiny, through the original prince's experiment and through the question of what it means to insert oneself into canon events. Responsibility and power.

**[OPEN]** Unresolved by design: who he was before; why his memories are incomplete; why he was transferred when he was not dying; whether the original prince's experiment erred; what exactly the prince discovered about causality; how far the ability develops and what sets a legend's scale; whether it can eventually work without an object; what a partial recital does.

> **Editorial note.** Legend Creation is `reputation.py` as a magic system. The simulation already models standing as a real deed multiplied by how far word of it has travelled — value that becomes materially effective as a function of propagated belief. On Continent Three that mechanic is the physics. If the player ever reaches this continent, the project's reputation model and the world's magic are the same object, which is an unusually clean piece of alignment to have arrived at by two separate routes.
---

## 15. Continent Four — Evolution

### *House Blue*

**[CANON]** Continent Four's replacement system placed the development of life under the governance of **a chimera** — a being that controls how the world evolves. That being is also the mechanism by which the entire partition ends (see §8).

### 15.1 The chimera

**[CANON]** The chimera evolved continuously, driven by a conviction: that **the human form is the perfect endpoint of evolution**. In pursuit of that form it passed through stages. One of those stages was a **Demon King**.

The hero party believed they were fighting the world's great enemy. They were interrupting an intermediate stage of something still in progress. The chimera continued, eventually evolved past the rules of the world itself, and in doing so broke the Line.

> **Editorial note.** This is a considerably stronger device than a false climax. The party did not fail, and they were not deceived by an impostor — they correctly defeated a real Demon King, and the category was simply wrong. A continent whose system is *evolution* produces an enemy that cannot be finished, because finishing is not a thing its nature does. It also means Continent Four's story properly begins where a conventional fantasy ends.

### 15.2 Principal characters

| Character | Detail |
|---|---|
| **Alan** | The hero who defeated the Demon King. Formidable in magic, martial arts and direct combat. He loves the Saintess. Credits the whole party rather than claiming the victory alone. |
| **Jeremiah "Jay" Blue** | Alan's younger brother. Eccentric; avoids noble gatherings, partners and family expectations. His strengths are logistics, tactics, planning and management. |
| **House Blue** | A historically powerful house with longstanding distrust of the royal family. Values its independence highly. |
| **The Princess** | Royal. Admires the bond between Alan and Jay. Has no full siblings. Not positioned as Alan's romantic match. |
| **The Saintess** | The woman Alan loves. **[OPEN]** Her religious nation is unnamed. |
| **The Blue parents** | Pressure Jay to mature and take on responsibility rather than continually avoiding society and expectation. |
| **The hero party** | The wider group that defeated the Demon King. |

### 15.3 Jay's contribution

**[CANON]** Jay's contribution is deliberately unlike his brother's. Alan is the visible combat hero. Jay's value came through logistics, tactical planning and systems-level thinking: during the war he **proposed and helped construct railroads** that supported evacuation and trade, improving logistics and management across the war effort.

It is a contribution whose importance is systematically understated by conventional heroic narrative — and it is the thematic seed of the entire Contribution Index. Visible heroism and invisible structural contribution both change history; only one of them gets sung about.

### 15.4 The political aftermath

**[DRAFT]** The recovered chapter-one outline ends after the Demon King's defeat. With the common enemy gone, nations resume pursuing their own interests. Former allies begin worrying about revenge from the defeated enemy's surviving followers. The hero returns home.

A farewell or return-home sequence introduces Jay as Alan's eccentric younger brother and establishes him as the story's central mystery. The focus shifts from the public image of the hero toward the less obvious person whose influence may have been overlooked.

**[CANON]** The seal breaks before this unravelling completes.

### 15.5 House Blue, the Crown and the Saintess

- Alan and the Princess are not romantically interested in one another.
- Alan is in love with the Saintess.
- A marriage between Alan and the Princess could be read internationally as the royal family absorbing House Blue's power.
- House Blue's distrust of the crown makes its independence a live political concern.
- The Princess's interest in the brothers is rooted substantially in admiration for their bond rather than in matchmaking.

### 15.6 The Princess visits House Blue

**[DRAFT]** A later scene. Magical messaging is commonplace in this world and not reserved for wartime, so the visit is arranged ordinarily. Present: Alan, Jay, their parents and the Princess. She finds the brothers' affectionate teasing and closeness endearing — particularly because she has no full siblings of her own. Jay continues avoiding noble gatherings and family expectations; his wartime logistics and tactical contributions remain understated while he is volunteered for further ministry work. The chapter ends with the Princess inviting House Blue to a celebration one week later, which the hero party and the Saintess will also attend.

### 15.7 Themes

The gap between public recognition and actual contribution. The political consequences of heroic status and marriage alliance. A powerful house's determination to stay independent of the crown. Sibling affection, teasing and family expectation. The transition from wartime unity to peacetime rivalry and self-interest. The role of infrastructure and logistics in determining the outcome of history.

**[OPEN]** Jay's progression after the Demon King's defeat, and the shape of the arc that carries Continent Four from the false victory to the breaking of the Line.

---

## 16. Continent Five — the Classless World

**[CANON]** Continent Five received the replacement the reformer actually wanted: **a generic magic system, with no classes at all.** Anyone can wield magic. Anyone can wield martial arts. Capability is not assigned at birth.

**A clarification, since §19.1 settles that no continent has a class system.** What distinguishes Continent Five is not that it lacks classes — nowhere has them any more. It is that Five received **no distinctive organising power in exchange**. The other four were each handed a new force that reorganises life around itself: night and light, time, belief, evolution. Five was handed the removal and nothing else. It is the null replacement, and the only continent where what happened is simply that an injustice stopped.

> **Editorial note.** That makes Five the reformer's success case and the project's control group twice over. It is also why both of its storylines argue about whether capability can be earned, measured or fairly constrained: a culture that received no new system, and merely lost an old unfairness, is exactly the culture that would spend itself asking what anyone is actually worth. Two independently conceived stories converging on that question is strong evidence the placement is right.
>
> The folder name `05-classless` is now slightly misleading, since every continent is classless. `05-null` or `05-unchanged` would be more accurate if it is ever worth renaming.

Two storylines are set here.

### 16.1 *The Prideful Prince*

**[DRAFT]** Note: the stories document still describes this concept as standalone and unrelated to the author's other concepts. That note is superseded — it belongs to Continent Five.

#### Premise

The protagonist is a rebellious young royal, **born third in a family of eleven children**. Though not the firstborn, he is a leading candidate for Crown Prince. He has been raised to believe himself superior and has repeatedly been told so, and he is exceptionally gifted in both magic and martial arts.

His first impression is usually terrible — egotistical, condescending, prideful. Anyone who watches him fight understands immediately that the confidence is backed by extraordinary ability.

**The design intent is explicit and important:** this is *not* an arc in which pride is shattered by a shallow challenge or a simplistic lesson about bloodline. Encounters with people from different backgrounds reveal the reasoning behind his worldview. They need not change him or make him abandon his beliefs; they flesh out and test ideas he already holds.

#### His worldview

He does not particularly believe in destiny. He believes in **probability, established order, and the unequal distribution of ability and circumstance**. He regards people who struggle against clearly impossible odds as foolish when the likely outcome is already apparent.

He sees himself as someone who **tilts the scales**. The order of the world is, in his view, already legible, and his own power and position place him above other people's ordinary calculations and efforts. What others do can seem ultimately insignificant to him, because he believes his presence determines outcomes.

His pride is not only about personal talent. At times it extends to a belief that his position gives him authority *and responsibility* over others — which reads as mere arrogance until circumstances reveal the duty attached to it.

#### Bloodline and identity

A confrontation: an army general asks him, *"Who are you without your bloodline?"*

He does not lash out. He considers the question poorly constructed and rejects its premise. His bloodline is inseparable from his identity — without it he would not have been born the person he is. It shaped his talents, abilities, connections, experiences, education, relationships and opportunities. Asking who he would be without it is, to him, like asking a fisherman who he is without a rod: remove something foundational and you are no longer asking about the same person.

He considers this a rational answer. His delivery and condescending tone can make an otherwise considered argument sound crass or insulting, which shapes how different characters react to him.

#### Royal duty

**[DRAFT]** In one planned storyline, nobles and commoners from his academy are taken hostage in a foreign country. He creates an escape route for the group, orders everyone else to leave, and stays behind to delay the enemy.

Asked why he is not prioritising his own survival, he explains that protecting his citizens is his duty as a royal. Every citizen is his responsibility regardless of gender, age or social background, and he is prepared to die trying.

This reveals the other dimension of his pride: he does not merely believe himself superior to others, he believes being royal places the burden of protecting them on him.

#### The commoner

He first became fascinated with magic after witnessing it as a child, and learned quickly that **magic has hard genetic limits** — the highest tiers are generally accessible only to prestigious bloodlines or to the exceptionally naturally talented.

He is talented, more so than some nobles, and he understands that his own genetic makeup may prevent him from ever reaching the true pinnacle. He struggles with an inferiority complex and resents the limits of his birth. He does not pretend effort erases every difference; he knows some advantages cannot be made up, however hard anyone works.

He keeps going anyway. At every hurdle he gets back up and tries a different approach. He does not need to believe he is destined to win. His defining quality is that **failure does not stop him from attempting something again.**

To him, true magic is not spectacle or flashy light. It is **the ability to change the world** — and his own repeated attempts to make progress, despite his limits and despite how he may look doing it, are an expression of that. His central idea: *"You can change the world."*

He challenges the protagonist ideologically rather than through constant direct argument. Their different readings of ability, probability, effort and possibility generate the contrast.

#### The bet and the revised rule

The protagonist believes fighting impossible odds is irrational, and at some point bets that the commoner cannot accomplish a particular feat. The commoner succeeds. The protagonist loses the bet.

**The commoner's defining achievement is to revise a well-established rule of magic in one specific domain.** Not to prove every magical limit false, and not to make the system arbitrary — one rule is reconsidered, and the result gives concrete form to his belief that change is possible.

The candidate rule concerns **the relationship between mana capacity and spell output**. The accepted understanding is that a spell of a given scale requires a corresponding quantity of mana held internally. The commoner approaches it differently: rather than treating internal capacity as the direct determinant of output, he investigates whether **refinement and spell construction can increase the output obtained from a limited quantity of mana.**

The proposed model: internal capacity provides the available mana; refinement and the construction of the spell determine how efficiently that mana converts into output. **[OPEN]** A conceptual direction, not yet a specified magical system.

> **Editorial note.** This is the Contribution Index restated as a law of magic. The Index's founding claim is that equal quantities of activity do not create equal value — output is a function not of raw input but of how well that input converts into useful effect in context. The commoner's revision says exactly this about mana. A player who understands one understands the other.

#### The religious characters

The story includes religious characters who believe identity and individual gifts are God-given — that people are blessed with different gifts and bear a responsibility to actualise them. The protagonist does not necessarily confront them; he simply finds their beliefs unsubstantiated and does not share the interpretation.

One priest is planned as **young and optimistic** rather than old and grey. He does not dispute the protagonist's assessment of his own place in the world. He reminds him instead that he does not determine the final outcome:

> *"We may throw the dice, but the Lord determines how they fall."*
> — Proverbs 16:33 **[OPEN]** wording to be checked against the chosen translation.

The priest's position is not that human action is meaningless. People act, choose and make efforts; the final outcome is not theirs to command. It is a religious account of the difference between **influencing events and having ultimate authority over them** — which is precisely the distinction the protagonist's worldview elides.

#### Romance

**[DRAFT]** The protagonist struggles to understand a woman's heart. His prideful manner, intentional or not, gradually pushes his love interest away. This creates a domain in which his confidence, status, ability to reason and capacity to influence outcomes do not automatically help him.

#### Structure and cast

He interacts with people from a wide range of backgrounds at his academy — nobles, priests, mercenaries, adventurers, soldiers, commoners — and different characters form different impressions and interpret his pride differently. The intent is that these encounters reveal the many dimensions of the protagonist rather than funnelling him toward a predictable humility arc. Some see only an arrogant royal; others recognise the ability behind the confidence, the responsibility behind the position, or the limits in his understanding of other people.

#### Thematic contrasts

| Character | Outlook | What the contrast explores |
|---|---|---|
| Protagonist | Order, probability, hierarchy, personal authority | Whether exceptional ability and position justify his confidence in his own judgement |
| Commoner | Limits are real, but persistence and new approaches can still change things | Whether an unlikely outcome can occur without pretending inequality has vanished |
| Young priest | People act; God determines the final outcome | The distinction between influencing events and controlling their result |
| Love interest | A person cannot be understood or won through status and capability | His difficulty with another person's inner life |

#### Craft notes

**[DRAFT]** Recorded as guidance, not decisions. Avoid making every opposing character obviously wrong or intellectually weak — the strongest friction comes from coherent, defensible positions. The commoner's achievement is strongest if it exposes an incomplete understanding of magic rather than making the system arbitrary. The protagonist need not concede that probability has been disproved; he might read the result as an unusual outcome, or as a method he had not considered. His pride can have real consequences without a conventional defeat or personality reversal — for instance, causing him to misread a person or misunderstand what someone needs. The priest should feel like a person rather than a dispenser of scripture: humour, preferences, relationships, ordinary concerns. The love interest should have her own perspective and agency, and the conflict means more if she feels evaluated or misunderstood as an individual than if she exists to teach a lesson. The commoner should not become proof that hard work always beats talent; his victory can be specific and meaningful without erasing the limits he still faces.

**[OPEN]** His name, age and kingdom, and the identities and politics of his ten siblings. The exact rules, costs and limits of magic including the capacity/refinement/construction distinction. The specific feat in the bet and the precise principle revised. The commoner's personality beyond magic. The priest's background, tradition and motivations. The love interest's own goals and values. The academy's structure and how its groups come to interact.

### 16.2 *The Battle Royale — Strength Beyond Limitations*

**[DRAFT]** A fantasy medieval setting with a traditional noble hierarchy, where magic significantly determines strength, status and potential. The protagonist is **the son of a Marquis**, a talented young noble competing in a battle-royale tournament in a student setting.

#### The central mechanic

**The stronger the participant, the greater the restrictions imposed on them.** The purpose is to level the field: rather than letting the most powerful dominate through sheer magical output, participants must demonstrate actual combat capability under constraint.

Restrictions do not affect everyone equally. Some participants struggle badly because their style depends on exactly what has been restricted. Others, particularly the stronger contenders, perform well regardless. The protagonist is among those who prove that restriction alone does not prevent a capable fighter from succeeding — and his performance is especially impressive because he operates with skewed magical control and limited output, and does not compensate by finding ways to produce more power. He finds **entirely different applications for the limited resources available.**

Importantly, other strong contenders also perform well. He is not the only adapter, and the tournament should establish several genuinely formidable participants.

> **Editorial note.** A tournament that measures strength and then imposes proportional constraint is the Contribution Index pointed backwards: instead of pricing output in context, it prices advantage and taxes it. On the continent where class was abolished, a competition that handicaps the strong is exactly the institution that culture would build — and the question it is really asking is the one the whole project asks: what is capability actually worth, once you stop counting raw activity?

#### Combat philosophy

His defining characteristic is creative use of magic. Rather than enormous fireballs, massive explosions or overwhelming output, he looks for unconventional applications of existing abilities: reading the battlefield and identifying available resources; understanding the properties and behaviour of different elements; predicting the sequence and timing of incoming attacks; using environmental change; combining elements unconventionally; finding solutions that need minimal expenditure; adapting as the situation changes.

His decisions are not based on having the strongest spell available. He identifies what can be accomplished with whatever happens to be there. He treats the battlefield as an extension of his arsenal, and his reputation as "a ball of battle instincts" comes from recognising opportunities and acting on them where other students would block, dodge or try to overpower.

#### Featured battle — the mud, fire and ice sequence

Surrounded by several students who have teamed against him, with his magical control restricted, he faces three coordinated spells: water, fire and ice.

He reads the situation: the water spell arrives first; the fire finishes casting before the ice; the ice is a longer-casting barrage of icicles; his sword alone cannot both cut the water and deflect the fire; the temperature swing between fire and ice is exploitable; he cannot catch icicles bare-handed; but he has time to prepare a defence before the ice lands.

1. **Earth against water.** The incoming water dragon is designed to suffocate through prolonged exposure rather than to inflict impact damage. He does not try to overpower it — he kicks a chunk of earth out of the ground and uses it as a physical barrier. The water strikes the earth and saturates the soil, turning it soft and clay-like. Which is what he wanted.
2. **The mud cast.** Immediately after, he plunges his hand into the softened earth and forms a cast around his arm and hand — not armour conjured by earth magic, but a structure made of material already present, ready to be hardened.
3. **Fire as a kiln.** The flame-breath spell arrives. He does not block it; he lets the fire burn away the outer portions of the mud, and with the small amount of earth magic still available to him hardens what remains. An ordinary chunk of earth has become an improvised armoured glove.
4. **Catching the barrage.** The icicles arrive and he now has a hardened covering. He catches some of them with it, throws them back toward the opposing students' spell circles to disrupt their casting, and deflects the remainder with his sword.

The chain: *water softens earth → earth becomes mud → fire burns and helps harden it → earth magic reinforces it → hardened armour catches ice → ice becomes a counterattack.* Three attacks of three different elemental properties, used against one another, to create an opportunity.

#### Reputation and conclusion

His performance attracts considerable attention. He is a Marquis's son, which already confers prominence, but his performance establishes him as someone to watch — particularly because he **outperforms the princess**, the younger sister of the current king, in front of an audience of real political and social weight.

The tournament should not establish that everyone else is incompetent. Several strong contenders perform exceptionally despite their own restrictions; he distinguishes himself by approach rather than by being surrounded by weak opponents.

Afterwards he is asked how he managed so well despite the limitations placed on him, and the question becomes the centre of his post-tournament speech. The intended line:

> **"To the strong, limitations don't matter."**

It is supported by the other strong contenders' performances, and the underlying message is that limitations may change how someone fights but do not necessarily determine how capable they are.

**Central character philosophy:** strength is not merely the ability to impose your power on a situation; it is the ability to find a way forward regardless of the situation you are placed in.

A fight involving this character should leave the audience thinking *"how did he come up with that?"* rather than *"that was a powerful spell."*

---

## 17. Unplaced material

### 17.1 The isekai and salt concept

**[DRAFT]** A separate concept exploring an isekai arrival in a medieval world where iron is already normalised, with magic, martial arts, kingdoms and a royal family. The discussion was playful but contains worldbuilding and economic ideas that could be adapted.

**Salt as a world-changing intervention.** The central idea: make salt abundant and rename it *"J.S."* or *"Jeremiah Salt"*, creating an everyday cultural legacy. The point is not fame through a monument but having ordinary people unconsciously encounter the name through a useful commodity. The surrounding economics covered geography-dependent availability, solar evaporation, boiling brine and rock-salt mining, with distribution, storage and political monopolies identified as the important levers. Salt was framed as a volume business; spices as higher-margin goods.

**Political and technological ambitions.** Access to royal resources through marriage into the royal family; learning magic and martial arts from the best available teachers; and the *"Jeremiah"* prefix as a recurring mark of quality on inventions and infrastructure — the Jeremiah Suspension Bridge, Jeremiah Railways.

**[OPEN]** Whether this is a separate protagonist concept, a self-insert story, or a source of ideas for the broader world. Its relationship to the five continents is undecided.

> **Editorial note.** The salt concept is the Contribution Index's thesis in its purest form — value created by making a scarce necessity abundant, with the reward arriving as name recognition propagated through ordinary use rather than as treasure. It is also the clearest statement anywhere in the material of what "contribution" is supposed to feel like from the inside. If it does not become a storyline, it is still the best available tutorial for the economic layer.
---

# Part Four — The Player

## 18. Entry

**[CANON]** The player describes the kind of person they want to be, or the life they want to begin with, in their own words. The system interprets that description and maps it to the closest supported starting scenario.

**[CANON]** The system does not promise impossible destinies because a player wrote them into the prompt. It approximates the request honestly: a player asking to begin as an all-powerful ruler is offered the closest feasible noble or royal start, not a fabricated position that breaks the world's social and political logic.

### 18.1 What the AI personalises, and what it does not

**[CANON]** The AI personalises opening dialogue, local context, lore, relationships and small side-story details. Contextual lore is a legitimate use — being a descendant of a hero from three thousand years earlier can enrich an identity without altering the rules.

The AI does **not** freely invent new mechanical powers, bypass role constraints, or rewrite the underlying simulation.

### 18.2 Starting position is not destiny

**[CANON]** The player's starting role affects early access, social treatment, resources and available routes, and should not make the wider world permanently inaccessible. Possibilities are discovered through interaction. A villager cannot issue royal decrees, but may be able to influence a local market, persuade people, build wealth, acquire knowledge, or eventually change their social position. The world enforces believable limits without making every limit permanent.

## 19. Starting lives

**[CANON]** Roughly **15 to 30 pre-programmed starts**. (An earlier version of the design used about 15; a later one described 15–30.)

Recorded examples: a farmer, a chief's son, a merchant's son, a mercenary, a royal or noble. Route families noted: village, noble/academy, merchant, mercenary, royal.

**[OPEN]** The complete list of supported starting identities, and exactly what changes mechanically between them.

### 19.1 Class in the present day

**[CANON]** There is no class system. There is only the word.

The game presents its premise, its setting and its opening, and then asks *who do you want to be?* The player answers in their own words — *the son of a fisherman in a country whose economy is failing* — and is spawned into that life. **There is no class selection step.** Nothing is picked from a list.

From there the player does whatever they want. Become a merchant. Become a cook. Become a fighter, and if a fighter, fight with a sword. Want to cast instead? Cast. Carry a sword, a staff and a shield at once and use all three. Open with the blade and finish with a spell.

> **"Class" is a player-applied description, not a game-applied constraint.** Saying *I'm a mage* means precisely and only *I do magic*. It confers nothing, forbids nothing, and can be contradicted the moment it stops being true.

No restriction, no gating, no penalty for switching, no progression lost by acting outside a label. The word survives because people still use it about themselves. The system behind it does not exist.

**[CANON]** This settles the question of whether a starting life is a class. It is not. A starting life is **social position** — a family, a place, a set of circumstances, a set of people who already have opinions about you. It is where you begin, not what you are permitted to become. Capability is never assigned.

> **Editorial note — why this is worth writing down.** The instinct is that a system which does nothing needs no documentation. The opposite is true here, for three reasons.
>
> **It is deliberate negative space, and this world contains a version that isn't.** The Class Era had classes that gated, taxed and reshaped the people who held them (§4), and that era is this world's history. Any reader arriving from it — or any contributor with ordinary RPG instincts — will assume class does *something*, and will reach for the obvious additions: a bonus for acting in-class, a penalty for switching, an archetype multiplier. Stating the absence is what prevents the system being quietly rebuilt by accident.
>
> **The absence is the worldbuilding.** The reformer abolished a world that priced who you were. Ten thousand years later, "class" is a word people use about themselves and nothing more. That is the evidence the reform worked, and it is told by a mechanic that isn't there rather than by exposition. It also reads as the god-forsaken condition made universal — imitate anything, switch instantly — with the curse that made it a curse removed.
>
> **It is a hard constraint on the Accountant.** If class confers nothing, then **nothing about a player's identity may modify their reward.** No class multiplier, no archetype bonus, no trade bonus for merchants. The Index prices the effect and only the effect. That forbids an entire family of future design decisions that would each look reasonable in isolation and would, together, reconstruct the thing the world was partitioned to destroy.

## 20. Canon events and routes

**[CANON]** The world follows a calendar and contains **canon events that occur whether or not the player is present.** The player's route changes their proximity to those events — what they know about them, who they encounter, and whether they participate.

The worked example is a war. A mercenary character might fight in it. A villager may experience it through rumours, shortages, troop movements, and news carried by travellers. The event remains part of the world's history; each life intersects it differently.

**[CANON]** Canon does not mean a railroaded story. Major events can be fixed while the player's role, relationships, decisions and consequences remain variable. A noble character might have access to an academy storyline; a mercenary might meet the same political conflict through military service. A route changes how the player encounters shared events rather than requiring a separate universe per starting identity.

NPC dialogue and information access should reveal the world in ways consistent with the character's role and location.

**[OPEN]** The definitive historical timeline and the full list of fixed canon events, per continent. Note that §11 flags a prior question: because the partitions were sealed, each continent has run its own calendar.

## 21. The opening arc

**[CANON]** Depending on the canon event the player receives, there is roughly **a dozen hours of storyline** to get through before the remaining continents open up.

The player's starting life therefore determines which continent they begin on, and the opening act is that continent's storyline — a complete, self-contained arc inside one system, with no knowledge that the other four exist.

**[OPEN]** Whether the opening arc is the continent's canon storyline as experienced from the player's vantage, or a parallel arc of the player's own that intersects it.

## 22. Convergence

**[CANON]** After a certain point all continents become traversable, and the player can interact with characters from the other storylines. The seal breaks (§8), the systems begin to mix (§9), and the world becomes one again for the first time in ten thousand years.

**[OPEN]** Continent states. If Continent One's canon ends with the night conquered, then whether the player arrives before, during or after that determines what the place *is* — who holds power, whether the Light Cartel still stands, whether the stars are visible. The same applies to all five. The combinatorial surface is large.

> **Editorial note.** A cheap discipline that keeps this tractable: give each continent two or three authored macro-states rather than a continuous timeline, and let arrival order select between them. Three states across five continents is a manageable authoring load and still produces a world that visibly remembers what happened.

## 23. The second playthrough

**[CANON]** A second playthrough beginning from a different starting life creates a **knowledge gap the player can exploit**. The player knows things their new character has no business knowing: which events are coming, who matters, where the leverage is.

This is the design's cleanest alignment between fiction and mechanic. The project already has a name for an asymmetry of exactly this kind — the **isekai information edge**, in which villagers act only on what they can observe and only the player sees the Accountant's fair-value channel. On a second playthrough, the player's own out-of-character memory becomes a second information edge, legitimately earned.

> **Editorial note — the one failure mode to design against.** Foreknowledge must buy **leverage, not skips**. If knowing the story lets a player short-circuit the twelve-hour opening, the replay hollows out and the world shrinks each time it is learned. If it instead buys *position* — you know the shortage is coming, who to reach before anyone else does, which hero will shortly need something, which noble is already compromised — then knowing more makes the world feel larger, because knowledge finally becomes actionable.
>
> The economic layer already rewards precisely that shape: **forecasting contribution** credits correctly anticipating a shortage before it becomes critical. Second-playthrough foreknowledge should route into the Contribution Index, not around the content. Knowing where the mill should go is worth something; skipping the act in which the village needed one is worth nothing.

## 24. Who the player is

**[CANON] — settled.** The player can be anyone. The answer is not one of the two obvious options; it is all of them.

### 24.1 The cast, in three tiers

| Tier | Count | Role |
|---|---|---|
| **Pillars** | a handful | Characters with strong influence over the storyline, who carry the main plot forward. |
| **Named supporting cast** | roughly 10–15 | Very important characters who are not the headliners. |
| **Everyone else** | the world | Anyone else alive in the era. |

**The player may inhabit any tier, or none of it.** They may take a pillar and live the arc written for them. They may take one of the ten to fifteen. Or they may describe, in their own words, somebody the world has never heard of, and be that person instead — which is what the freeform entry in §18 is for.

### 24.2 Main character, side character, mob

These are **labels for the writers, not rules in the world.** They exist so the team can keep track of who is who. They confer nothing and restrict nothing.

Specifically: **plot participation is not gated by label.** A main character and a mob can take part in the same event and the same storyline. In the prequel's world only a main character could touch the main plot points; here a mob can too, and that change is the whole point.

A fisherman's son is a mob. That means only this: **the world will carry on regardless of what he does.** It is a statement about the world's indifference, not about his ceiling — and the same is true of the prince standing next to him.

> **Editorial note — a correction.** An earlier reading of this archive proposed that the player is an *anomaly* in the prequel's sense. That is wrong, and the author has said so directly. See §24.3.

### 24.3 What an anomaly actually was, and why the player is not one

**[CANON]** In the Class Era, taking a class sealed half your destiny, and every subsequent in-class action sealed it further. An **anomaly** was a person who went beyond what their destiny required of them — past the class limit, past the gradient, past the life the system had priced for them. That is why anomalies either changed the world or vanished without trace: there was no middle outcome for someone acting outside the curve.

**[CANON]** After the reform, effectively everyone became an anomaly. A term that applies to all people distinguishes none of them, so it no longer describes anybody in particular — it survives, like "class", as vocabulary rather than mechanism.

So the player is not an anomaly in the prequel's sense. The player is simply free, along with everyone else in the world. That freedom is the reform's result, and it is the reason the three labels can be bookkeeping rather than law.

> **Editorial note.** This is a better answer than either option originally posed, because it keeps what each was reaching for. Canon events still run with or without the player, so the world retains its indifference. The freeform entry and the authored starting lives both survive, because the authored cast and the invented stranger are two doors into the same world. And the thesis is intact: if a mob can stand in a main character's event and change its outcome, then the question of who actually mattered is answered by what they did, which is precisely what the Contribution Index exists to measure.

---

# Part Five — The World as a Living System

## 25. Systems the player can affect

**[CANON]** The design explicitly includes player-driven change that is not pre-written quest content:

- **Infrastructure** — roads, highways, mills, irrigation, sanitation, magical transportation, and railways (established in-fiction on Continent Four as wartime logistics and evacuation).
- **Economy** — trade routes, taxes, tariffs, markets, supply chains.
- **Politics** — diplomacy, laws, taxation, authority, relationships between groups.
- **Knowledge** — information discovered, withheld, shared, distorted, forgotten or propagated.

## 26. Consequences must outlive the action

**[CANON]** A road is not a completed quest with a reward attached. It reduces travel time, enables trade, alters settlement growth, improves military logistics, and changes which places become strategically important. A sanitation system affects public health and settlement capacity. An irrigation project changes agricultural output and resilience.

**The value of a project lies substantially in the downstream changes it creates** — which is the same claim the Contribution Index makes, expressed as level design.

**[DRAFT]** Longer-term ambition: persistent, evolving worlds across playthroughs, where infrastructure, diplomacy and trade routes survive and are inherited by later runs. An earlier note describes the player dying and respawning with the game having an endpoint. These are different development horizons — a bounded game loop first, multi-generation continuity later.

**[OPEN]** The game's intended endpoint, and how death and respawn work in the first release.

## 27. A world with constraints

**[CANON]** The simulation is intended to be more controllable than the real world, not unconstrained magic. Rules, scarcity, geography, institutional power and limited information create meaningful boundaries. The world can be deliberately simplified while retaining enough causal structure for actions to have believable consequences.

## 28. The built world

**[CANON]** Buildings and settlements should express geography, resources, political power, technology, wealth, culture and historical development. Infrastructure should have measurable effects on trade, travel, defence, health, production and settlement growth. The built world is not decorative scenery detached from the simulation: a bridge, road, mill, irrigation channel, railway or sanitation network should change what people can do and how the surrounding economy develops.

**[OPEN]** Architectural styles, historical references, city plans, building types and visual inspirations. No particular style is recorded as an established preference. This remains an explicit research gap and should be populated by a deliberate design session rather than guessed.

> **Editorial note.** The five-system cosmology now gives architecture a brief it did not have before. Each continent has had ten thousand years of isolated development under different physics. Continent One builds for the Law of Perception — boarded windows, interior barriers, crystal mounting points, and a visible wealth gradient in how much of a building is lit. Continent Two has magic rails and static gates and no spatial mages. Continent Three builds around objects that accumulate legend. Five continents, five vernaculars, each derivable from its own system. That is a far better starting point than a catalogue of real-world styles.

---

# Part Six — Knowledge

## 29. NPCs are not omniscient

**[CANON]** NPCs do not get unrestricted access to the world's complete database. Available knowledge depends on role, geographic region, occupation, narrative importance, knowledge tier, memory and world progression.

- A **king** may know central political information, regional conditions and major events.
- A **scholar** may know less general politics but have deeper specialist knowledge.
- A **villager** may know local events and relationships and little of distant affairs.
- A **fisherman** may rely on local conditions, occupational knowledge and personal memory.

## 30. Knowledge-gating architecture

**[CANON]** The approach is a **tiered access graph**. Before an LLM generates an NPC response, a knowledge-distribution layer constructs a context specific to that NPC, selecting information according to role, region, story importance, knowledge tier, memory and regional data.

This is a world-simulation rule and not a dialogue-writing trick. It gives information ownership, accessibility, relevance, hierarchy and temporal state.

**[CANON]** The gate is enforced by **what the system puts into the view**, never by asking a model to forget. Privileged fields are not sent.

> **Editorial note.** The cosmology has just made this layer load-bearing in the fiction as well as the engine. Before the seal breaks, a Continent One villager's ignorance of Continent Three is not a database limitation — it is a fact about the world, and the strongest possible justification for the architecture. After the seal breaks, the propagation system becomes the mechanism by which five peoples learn that the others exist. The knowledge layer stops being plumbing and becomes the medium of the convergence act.

## 31. Propagation, distortion and loss

**[CANON]** Information travels through social relationships and geographic distance rather than appearing instantly everywhere. The model uses **propagation weight, fidelity and social distance**. A rumour may arrive late, arrive incomplete, or be distorted in passage.

Knowledge can be forgotten or become outdated. **NPC memory and world state are allowed to disagree**: a character may sincerely believe something that is no longer true.

**[CANON — implemented]** In the prototype this is deterministic and rule-based, runs every tick for every agent, and involves no LLM. It includes per-hop fidelity loss and **echo caps**: a hundred people repeating one rumour is not a hundred witnesses. A *false* claim can still move markets.

## 32. Knowledge as an economic resource

**[CANON]** Knowledge is itself a resource, because it changes what an agent can understand, predict and accomplish. Information creates economic value by letting an NPC or player anticipate shortages, discover methods, coordinate work or solve problems. The knowledge system is the bridge between the game world and the later Knowledge Pool concept (§44).

## 33. Dialogue tiers

> **Editorial note.** This section is analysis, prompted by studying how *Where Winds Meet* (NetEase / Everstone Studio, 2025) shipped LLM-driven NPCs at scale — the only major commercial precedent for this architecture.
>
> That game's publicly observable design puts live LLM dialogue on **ambient NPCs only** — townsfolk, shopkeepers, minor figures — while main story, named characters and all voiced content stay hand-authored. Within days of launch its developers were visibly narrowing those NPCs' topics further. Its LLM returns a line or two of text plus a small closed set of flags, and cannot create items, locations or quests. Where its design is weakest is precisely where this project is strongest: it has no propagation, no distortion, no memory that disagrees with the world, and no gating beyond a per-conversation context. On the dimension this project cares about, the commercial state of the art is behind it.
>
> Where it is genuinely ahead is **scope discipline**, and that is worth importing. A populated world in which every NPC is a live model call is a cost and latency problem, which this archive already lists as an open question (§51). The resolution is to tier them:
>
> - **Tier 1 — belief-to-line, deterministic.** The great majority of NPCs. Their held belief state is rendered into words by templates, with no model call. Free, instant, reproducible, and already implemented in the prototype (`villager_line`, `worried_voices`). An NPC who sincerely repeats a distorted rumour is fully expressible here.
> - **Tier 2 — live model dialogue at the edge.** The few interactions where negotiation, persuasion or judgement actually gates something. The merchant negotiation (§48) is the worked example. Expensive, bounded, flag-gated, and never inside the simulation tick.
>
> The prototype already contains both tiers. They were built separately and were not previously described as a single architecture.
>
> **A further gap, also from that precedent.** Nothing in this archive specifies how a player can tell which NPCs are live. In the commercial case, jailbreaking clustered exactly where the affordance was unclear — players probe boundaries they cannot see. The best decision that game made was telling the player, in the interface, that a conversation had a goal. This project should decide its equivalent deliberately rather than discovering it in public.
---

# Part Seven — Contribution and the Accountant

## 34. Contribution is not activity

**[CANON]** The Contribution Index begins from a distinction between **performing an action** and **making a useful contribution**. Equal quantities of activity do not necessarily create equal value. A contribution's value depends on the state of the world, scarcity, demand, usefulness, resource costs and downstream consequences.

Existing ways a thing can acquire value — scarcity, pragmatic usefulness, attributed or perceived value — are joined by a further one: **contribution toward an objective**. The system derives value from observable actions and their effects rather than beginning with an externally imposed currency.

### 34.1 The worked example

Two players cut down the same quantity of wood. A fixed-reward system pays them equally. The Index asks what that wood is worth **in the current state of the economy**. If wood is abundant, another unit has low marginal utility. If downstream manufacturing is constrained by a shortage, the same quantity may be worth a great deal more. And a player who anticipates the shortage and increases supply *before* it becomes critical creates additional stabilising value that neither of the other two created.

## 35. The core principle

**[CANON]** **The Contribution Index is a CALCULATOR, not the game.** It answers *"how much was that worth?"* — and it is essentially done.

**Never hardcode a scenario into it** — not wood, not food blight, not water. Every time a scenario becomes a special case inside the Index, the calculator has been mistaken for the game. The game is the *world* that produces problems and lets the player change them; the Index merely prices the change, uniformly, for any problem.

## 36. The four questions

**[CANON]**

1. **Did the player actually resolve a problem?**
2. **What was the problem?** (wood scarcity, a missing mill, a drought, poisoned food near a war…)
3. **How much impact did they have?**
4. **Reward accordingly.**

Questions 3 and 4 are the Index — largely built, and deliberately "done enough." Questions 1 and 2 are the **world model**, which is the real frontier.

## 37. The three layers

**[CANON]**

**Layer 1 — the world and its problems.** A general world-state model: typed, located **situations** — Needs or Problems — each with a **severity** the simulation tracks and updates. Wood scarcity is one instance; drought, a capital gap, poisoned food are others. The goal is that **problems are data, not code.**

**Layer 2 — the Contribution Index.** Given *"a problem's severity fell, and the player caused it"*, price the effect at fair value and attribute it. Two components:

- **Pricing and attribution of realised effect** — the Accountant plus a resource-lineage DAG that credits the original producer backward through the chain.
- **"Did the player cause it, or would it have happened anyway?"** — the **ghost-sim counterfactual**: run the world without the player's action and compare.

It must be **scenario-agnostic**: it prices any registered problem the same way, with no per-scenario code.

**Layer 3 — world change and interventions.** How the player acts on the world: a **curated library of pre-authored playable actions** — build a mill, dig a well, open a trade route, introduce crop rotation, haul grain to a famine — each with **preconditions** (reputation, capital, knowledge) and **effects** on world state. Acquiring the means is mediated by AI-agent negotiation. This is the hardest part, and the actual game.

**[CANON] Scope realism, settled: no story-on-demand.** The engine cannot invent a mill's assets and code at runtime. Instead, enumerate the hundreds of things a modern mind would plausibly do and make each a real, precondition-gated feature. Some will be missed — the player who invents an MMA league — and that is an accepted limit.

## 38. The loop that ties it together

**[CANON]** The three systems are not separate. They interlock:

> **Change the world** (Layer 3) → **the Index scores it** (Layer 2) → **the deed becomes a fact that spreads through the knowledge-propagation network** → that spread **is your reputation** → which **gates the next, bigger intervention** (Layer 3).

Reputation is not a new system. It is **your deeds propagated as knowledge through the same social graph that spreads scarcity rumours**. A merchant says yes to a proven name and no to an unknown villager's son because word of what you have done has, or has not, reached him. That loop **is** the game.

### 38.1 Worked example — the mill

A villager's son wants a mill. He approaches a **merchant** and proposes a deal: a loan of capital and some men, as a joint venture — here is what I put in, here is what you put in, here are the terms and the interest. The merchant reasons like a merchant, using **his own gated knowledge** (trade routes, the political situation) *and* **the player's standing so far**, and answers yes, no, or counter. On yes, capital transfers; the game recognises the intent and offers the pre-authored *build mill* action; the finished mill changes world state; the Index scores the effect; the deed propagates; reputation grows — unlocking larger deals.

Systems this single example requires: reputation as propagated deeds; AI-agent negotiation strictly at the edge; knowledge-gating of what the merchant knows and will reveal; a capital and loan mechanic; the intervention library with preconditions and effects; and Layer 1 state for Layer 2 to price.

## 39. Contribution categories

**[CANON]** Recorded design categories, not a finalised scoring formula:

- **Direct contribution** — producing a useful output or supplying a needed resource.
- **Forecasting contribution** — correctly anticipating future demand, shortages or changes in world state.
- **Downstream stabilisation** — preventing a bottleneck or reducing disruption in dependent production.
- **Reserve-stress contribution** — relieving pressure on scarce or strategically important reserves.
- **Transformation** — converting raw inputs into more useful intermediate or finished goods.

**[OPEN]** Exact weights, thresholds, decay rules and anti-exploit mechanisms.

**[CANON]** The reward structure should create an incentive to move beyond repetitive low-order activity. Gathering is a contribution; processing into higher-value goods can be a greater one; identifying and resolving a production bottleneck can be greater still. The system should recognise increasingly sophisticated contribution **without assuming that complexity alone guarantees usefulness.**

## 40. The AI Accountant

**[CANON]** The Accountant is **not** a blockchain validator. A ledger can confirm that a transaction occurred; the Accountant must evaluate what the action *accomplished* and what reward is proportionate. It is an evaluation layer above the transaction record.

It observes inputs, actions, outputs, environmental conditions and subsequent effects, evaluates contribution in context, and assigns rewards based on usefulness and impact. It is an **observer, not a planner.** It pays out only when a resource does realised stabilising work — is consumed to meet a real need — and it prices at **fair value**, so solving a crisis is rewarded rather than zeroed out. It also polices exploitation: hoarding a cornered stock during scarcity draws a holding fee.

### 40.1 From explicit rules to adaptive valuation

**[CANON]**

- **Early stage** — explicit rules and deterministic measurement in a tightly controlled simulation.
- **Intermediate** — statistical models and machine-learning components for more complex relationships.
- **Later** — increasingly sophisticated reasoning estimating indirect effects, future value and causal relationships.

Begin with outcomes that can be measured reliably before attempting to value ambiguous contribution.

### 40.2 Feedback and correction

**[CANON]** The Accountant's valuation is a **hypothesis** about the value of an action. The system then observes what happens. If a forecasted contribution fails to produce the expected benefit, the model's assumptions were wrong. If an initially undervalued contribution becomes foundational to later production, the model missed a relationship.

The design therefore tracks valuation errors and corrections. The objective is not perfect judgement on day one; it is to **make errors observable and reduce systematic bias over time.**

### 40.3 Governance

**[CANON]** A hybrid model. The AI performs continuous accounting because a human council cannot review every contribution in a growing system. Human reviewers intervene in exceptional cases, high-impact decisions, uncertain valuations, or evidence of systematic bias.

A **research council** is one proposed mechanism. Its composition could combine expertise, random selection among qualified participants, and contribution-based reputation — reducing the risk that one small group permanently controls valuation. The council audits and improves the Accountant; it does not replace continuous automated accounting.

**[OPEN]** The governance model for disputes, appeals, model updates and exceptional valuations.

### 40.4 Ledger and blockchain

**[CANON]** Blockchain may provide transparent, tamper-resistant records of ownership, transactions and contribution history. It does **not** determine whether a contribution is valuable. The Accountant solves valuation; the ledger records events and allocations. Separate architectural layers.

## 41. Mana, and measurement before monetisation

**[CANON]** **Mana** is the internal accounting unit for validated contribution. At this stage it is conceptual and explicitly **not** a publicly traded cryptocurrency. The goal is to test whether economic units can be issued in proportion to useful productive activity without runaway inflation and without rewarding meaningless repetition.

> **The core rule: measurement precedes monetisation.** A token cannot fix a broken valuation mechanism. If the system rewards activity rather than useful output, participants will optimise for the metric instead of improving the world.

## 42. Adversarial behaviour

**[CANON]** The prototype must test whether participants respond productively to rewards, whether issuance creates inflation, whether markets remain stable, and whether the scoring system can be gamed. Cheating and metric gaming are treated as real problems rather than issues to be waved away. The system must distinguish genuine improvement from activity designed to manipulate the accounting model, and must track the **economic consequences** of actions rather than merely counting them.

---

# Part Eight — The Olam Framework

## 43. What Olam is

**[CANON]** *Olam* is the name used in the technical prototype documentation for the controlled virtual contribution-economy system.

**[OPEN] — the most load-bearing unanswered question in the project.** Whether Olam is the same project as the fantasy game, its prototype, or a separate technical initiative. The answer determines whether the simulation ever needs to host *this* world, or whether it is a research product that shares DNA with the game and ships independently.

> **Editorial note.** This question is currently being answered by default rather than by decision. The prototype has seven registered scenario worlds — `frostpine`, `tidewater`, `guildhall`, `plaguewatch`, `emberforge`, `dustveil`, `fallowmere` — and none of them is a place in this setting. They are abstract archetypes chosen to prove the modularity claim, which they do. But every further generalisation makes Olam a better research product and brings it no closer to being Continent Four. Both are legitimate projects. Only one of them needs the five continents.

## 44. The Knowledge Pool

**[CANON]** The longer-term vision is a knowledge economy in which people contribute research, proofs, software optimisations, datasets, hypotheses, engineering solutions and other intellectual work. The AI Accountant evaluates novelty, utility, dependencies and downstream impact. Contributors earn rewards for validated contributions and can use them to access services, fund research, or increase their own capacity to contribute.

The technical documentation describes the model as **"pay to learn and learn to earn."** The Pool becomes more valuable as contributions accumulate and connect to later research, applications and implementations.

## 45. Two roadmaps, deliberately kept distinct

**[CANON]** The material contains two related but different roadmaps. They overlap and should not be merged without further design work.

### 45.1 The staged AI/product roadmap

| Stage | Purpose |
|---|---|
| **Phase 1A** | A small simulation where the Accountant learns to evaluate rewards, infer processes and distinguish valuable from non-valuable actions. |
| **Phase 1B** | Add knowledge-gating and structured information so agents and NPCs operate with limited, role- and region-specific knowledge. |
| **Phase 1C** | Package the system as a modular product for game studios, research labs and behavioural-science groups. |
| **Phase 2** | Move beyond the constrained simulation; investigate learning from real-world processes, physics and economies. |
| **Later** | A contribution-indexed knowledge economy with human researchers contributing to a shared pool. |

### 45.2 The Olam contribution-economy roadmap

| Phase | Purpose |
|---|---|
| **Phase 0** | Formalise the contribution protocol: definitions, measurement, reward issuance, decay, validation, governance. Mana stays conceptual. |
| **Phase 1** | Build a closed virtual contribution economy; test the accounting model. |
| **Phase 2** | Introduce an internal market for research, services and projects. |
| **Phase 3** | Introduce external demand; test whether outputs have independent value. |
| **Phase 4** | Explore whether efficiency and automation can create a parallel stability layer. |
| **Phase 5** | Connect mature virtual and physical economies. |
| **Phase 6** | Explore a parallel civilisational protocol in which knowledge contribution becomes a major source of economic mobility. |

## 46. Layered technical architecture

**[CANON]**

| Layer | Responsibility |
|---|---|
| **World** | Defines the environment, entities, resources, rules, state and measurable consequences. |
| **Knowledge** | Stores information; controls access, relationships, propagation and memory. |
| **Accounting** | Evaluates contribution and estimates contextual value. |
| **Economic** | Converts validated contribution into rewards and economic leverage. |
| **Governance** | Audits valuation, handles exceptional cases, changes the rules. |
| **Ledger** | Records transactions, ownership and contribution history. Blockchain is one possible implementation. |

## 47. Potential external users

**[DRAFT]** Game studios seeking deeper world simulation, economic systems or reactive NPC ecosystems. AI research labs interested in process inference, reward evaluation or agent behaviour. Behavioural-science groups seeking controlled environments for studying decisions under different incentives. Researchers and institutions participating in a later knowledge-contribution economy.

A modular, plug-and-play system for other games has been proposed as a potential commercial product: a studio could integrate the economic and world-simulation layer without rebuilding it.

---

# Part Nine — Implementation State

## 48. What exists today

**[CANON — implemented]** A Python simulation core precedes a fuller Unreal Engine 5 implementation. The repository is engine-agnostic and designed to drop underneath a UE5 client unchanged.

**Architecture — "one brain, many bodies":**

```
SimCore (the simulation)  ←  GameSession (the game's rules)  ←  a View (the skin)
   engine-agnostic             engine-agnostic, no rendering     pygame / terminal / …
```

A new presentation is just another View over the same `GameSession`, changing nothing in the rules or the simulation. A terminal View sharing no code with the pygame View is the living proof.

**Status:**

- **Phase 1 finalised.** The engine-agnostic contract is frozen at v1.5 (additive-only); save/load is implemented; the golden master is locked at 16 scenarios and 225 metrics, byte-identical.
- **Layer 2 is universal** via a data-defined Need/Problem registry — no per-scenario scoring code.
- **Seven worlds run as data** — `frostpine`, `tidewater`, `guildhall`, `plaguewatch`, `emberforge`, `dustveil`, `fallowmere`. Each fires a real crisis, save/loads byte-identically, and drives through the contract. Adding a world is proven to be one data entry.
- **Layer 3 exists** as a reputation- and capital-gated intervention ladder (relief shipment, capital, crew, granary, trade route), scenario-agnostic.
- **Reputation is propagated deeds** — a real implementation, not a proxy. It reuses the knowledge-propagation engine keyed by subject agent instead of by resource, on its own RNG so the economic propagation stream stays byte-identical. `standing = contribution × reach`, where reach is the fraction of the village that has heard of you.
- **A scenario-agnostic playable View** plays any registered world through the contract.
- **The contract has a JSON wire format** a UE5 or web client can drive.
- **The foundation gate** runs 21 checks and must print `FOUNDATION HOLDS` before and after every change.

**[OPEN]** Per-world rendering in the pygame body, and the "is it fun" playtest on the lead world.

## 49. The non-negotiables

**[CANON]** These are enforced in the repository and should not be relaxed without a deliberate decision:

1. **The wall.** Every action passes through the engine-agnostic contract.
2. **The contract is frozen** and additive-only.
3. **The golden ritual.** The baseline must stay byte-identical; new mechanics are captured additively.
4. **Flag-gate new mechanics off by default.**
5. **Determinism.** The simulation is seeded and byte-reproducible.
6. **The LLM lives only at the edges** — dialogue, negotiation, *proposing* world-changes — and never holds quantitative state or mutates world truth.
7. **The authored causal model is load-bearing.** The LLM proposes; the simulation validates.

## 50. The LLM at the edge — the merchant negotiation

**[CANON — implemented]** The one place a live model currently runs. It converts the deterministic Layer 3 gate into a two-gate system:

| Gate | Question | Who answers | Where |
|---|---|---|---|
| **Soft gate** | Will this merchant deal with me, and on what terms? | the model | the edge, between turns |
| **Hard gate** | Is the deal mechanically valid — real problem, capital present, preconditions met? | the simulation | inside the tick, deterministically |

The soft gate can only ever **narrow** what the hard gate already allows, or attach terms that become deterministic data. It can never grant something the rules forbid.

**The determinism rule.** The model never runs inside the tick. It runs at the edge, between turns, only when a player initiates a negotiation. Its output is captured as a schema-validated decision record — plain data — and only that record enters the simulation, via a contract intent. The simulation **replays from the record**, never by re-calling the model. Golden and headless tests use a deterministic scripted merchant; save/load replays a recorded deal rather than renegotiating it.

**Knowledge-gating.** The merchant sees only a deliberately partial projection: market reference prices he has observed, his own inventory and capital, public political and seasonal facts, a plain-language summary of what word has reached him about the player, and the proposed terms. He does **not** see other agents' internals, the Accountant's fair value — that is the player's isekai edge, and no NPC sees it — the true future, or hidden problem severity. Player-authored text in that view is framed as quoted, untrusted data, never as instruction.

**Bounds.** At most three merchant evaluations per negotiation. Strict schema on the decision. Cached persona prefix. Fail-closed on refusal, error, missing SDK or malformed reply — it can never fabricate an acceptance. Loans are authored simulation state with clamped interest and term; the model negotiates only numbers within authored bounds.

### 50.1 Known maintenance items

**[OPEN]** Three items of API drift and one documentation inconsistency, identified December 2026 and not yet fixed. They are confined to the single flag-gated edge adapter and touch neither the simulation nor the golden master.

1. **The model is a generation behind.** The adapter defaults to a model superseded by a current-generation equivalent roughly ten times cheaper for the same role, with a far larger context window. The upgrade cannot be made in isolation: the newer model has adaptive thinking enabled by default, which would consume part of the adapter's small output-token ceiling and risk truncating the decision — which the fail-closed path would silently read as a declined deal. The model change must be paired with an explicit low effort setting and more headroom.
2. **Forced tool choice is now rejected by the models the adapter escalates to.** The documented "override to a larger model for complex deals" path would fail every time. The fix is already specified in the project's own design document: structured output keyed to the decision schema, or automatic tool choice with a strict schema — the strict flag is already set.
3. **The persona cache may never engage.** The minimum cacheable prefix is model-dependent and a single short persona may fall below it, in which case the caching in the cost model is imaginary. Verifiable in one negotiation by asserting a non-zero cache read.
4. **Documentation inconsistency.** The design document's reference section names one default model, its own implementation note names another, and the code agrees with the second. An agent picking up the work reads the first and writes the broken path.

---

# Part Ten — Design Principles

## 51. Principles and tensions to preserve

**[CANON]**

- **Freedom within constraints.** Players can attempt ambitious change, but social position, resources, knowledge and authority matter.
- **A world that continues without the player.** Canon events and systemic processes do not wait for the protagonist.
- **Personalised narrative, stable mechanics.** AI can contextualise a life without inventing arbitrary powers or rewriting the rules.
- **Knowledge is local and uneven.** NPCs should know what they plausibly could know.
- **Contribution is not activity.** Reward useful outcomes and downstream effects, not raw repetition.
- **Visible heroism is not the only valuable contribution.** Logistics, infrastructure, planning and coordination change history.
- **Measurement before monetisation.** Validate the accounting mechanism before introducing speculative markets or tokens.
- **Automation with oversight.** The Accountant evaluates continuously; governance audits the exceptional and the systemic.
- **Persistence as a long-term ambition.** Infrastructure and political or economic change may survive across generations or playthroughs.
- **Separate canon from possibility.** A story idea, speculative scenario or suggestion should not silently become fixed world history.

---

# Part Eleven — Open Questions

Consolidated. Resolved items from v0.1 are marked.

### Cosmology and canon

1. ~~What is the world's history before the present day?~~ **Resolved** — Part Two.
2. ~~Are the five storylines the same canon?~~ **Resolved** — they are five continents of one world.
3. ~~What *was* a class?~~ **Resolved** — §4, from the prequel material. Still open: what determined which options a person was offered, and whether that mechanism survives.
4. If the partition was the wish and the partition is broken, is the rewrite unwinding? (§9)
5. The final name of the world and the game, and whether Olam is the same project. (§43)
6. The definitive timeline and canon event list, per continent — and whether the five run on a shared calendar. (§11, §20)
7. The world's regions, climates, geography, peoples, kingdoms and political institutions.
8. Where the isekai/salt concept belongs, if anywhere. (§17)

### The player

9. ~~**The player's relationship to the five protagonists.**~~ **Resolved** — §24. The player may be a pillar, one of the ten to fifteen named supporting cast, or someone entirely invented. Main character, side character and mob are writers' labels, not rules, and plot participation is not gated by them.
10. The complete list of starting identities and what changes mechanically between them. (§19)
11. ~~Whether a starting life is social position or a residue of the class system.~~ **Resolved** — §19.1. It is social position; there is no class system, only a word players apply to themselves.
12. The full list of opening sequences and route-specific storylines.
13. The intended endpoint, and the death/respawn model for the first release. (§26)
14. Whether the opening arc is the continent's canon storyline or a parallel arc. (§21)

### Systems and traversal

15. Whether a continent's system travels with a visitor, and whether a native can learn another grammar. (§9)
16. Whether the night curse spreads, lifts or holds after the break. (§9)
17. Continent macro-states, and how arrival order selects between them. (§22)
18. Architectural styles, city plans and visual references — per continent. (§28)

### The economic and AI layer

19. Exact formulas for Index scoring, Mana issuance, decay, reward caps and inflation control. (§39)
20. The method for distinguishing reward-caused repetition from other causes. (§2.1)
21. How propagation weight, fidelity, social distance, memory and misinformation are calculated in full. (§31)
22. The technical boundaries between the Python simulation, UE5, the dialogue layer and the Accountant.
23. The governance model for disputes, appeals, model updates and exceptional valuations. (§40.3)
24. How a player can tell which NPCs are live. (§33)

---

# Appendix A — Terminology

| Term | Meaning |
|---|---|
| **The Class Era** | The period before the partition, when the world assigned every person an unequal class. |
| **The Artifact** | The ancient tool capable of rewriting the laws of the world, at the price of an unknown equivalent replacement. |
| **Equivalent replacement** | The Artifact's law: what you remove is replaced by something of equal weight and unknown content. |
| **The Line of No End** | The uncrossable boundary between continents created by the partition. Name provisional. |
| **The universal energy** | The single substance underlying all five continental systems; the class system was one shaping of it. |
| **The Chimera** | The being governing Continent Four's evolution; believed the human form was evolution's endpoint; appeared as the Demon King at one stage; broke the Line by evolving past the world's rules. |
| **Divine Resonance** | Continent One's progression system: strength from genuine connection with the Creator and awe at creation, accrued by travel. |
| **The Law of Perception** | Continent One's rule: monster and human can perceive each other only if the human looks first. |
| **The Light Cartel** | Continent One's international noble circle, pacted with high supernatural powers to keep humanity enslaved by night. |
| **Legend Creation** | Continent Three's protagonist ability: recite a legend and reality follows, given genuine belief and an anchoring object. |
| **Contribution Index** | A system for evaluating contributions in context rather than equating value with activity. |
| **AI Accountant** | The evaluation layer that estimates what an action accomplished and assigns proportionate reward. |
| **Mana** (system sense) | The internal accounting unit for validated contribution; conceptual, not a token. |
| **Knowledge Pool** | A growing repository of human intellectual contribution connected to downstream research and application. |
| **Knowledge gating** | Limiting each NPC's information by role, region, occupation, story importance and memory. |
| **Process inference** | Inferring the transformation between an initial state and an observed output rather than learning outcome patterns. |
| **Canon events** | World events that occur on the calendar regardless of the player's route. |
| **The isekai information edge** | The player's structural advantage: NPCs act on what they can observe; only the player sees fair value. |
| **Persistent world** | The ambition that infrastructure, diplomacy and trade survive across playthroughs or generations. |
| **Olam** | The name used for the controlled virtual contribution-economy system. |
| **The wall** | The engine-agnostic contract every action must pass through. |
| **Ghost sim** | The counterfactual run of the world without the player's action, used to establish causation. |

---

# Appendix B — Sources

This version consolidates:

- *Video_Game_World_Master_Archive_v0.1* (4 December 2026) — the previous archive, itself assembled from recovered conversation material and two technical documents (the Olam technical prototype and systems thesis, and the original explanations of the process-learning hypothesis, the Accountant loop and the staged roadmap).
- *story ideas compiled v1* — the five story concepts, including two chapters of drafted prose for Continent Two.
- The author's direct account of the cosmology and the five-continent structure, December 2026. This material exists nowhere in the previous documents and fills v0.1's deepest recorded gap.
- The working prototype repository — for the implementation state in Part Nine, read from the code rather than from documentation.
- A study of *Where Winds Meet* (NetEase / Everstone Studio, 2025) — the only major commercial precedent for LLM-driven NPCs at scale — for the dialogue-tier analysis in §33.

Where v0.1 was conservative because its sources were fragmentary, this version is conservative because the decisions genuinely have not been taken. The **[OPEN]** tags mark choices, not missing records.

---

# Appendix C — Changelog

**v1.2** — Stated the isekai premise as the project's essence in §1, with the comparison between different people in the same world named as the experiment. Rewrote §24 to settle who the player is: any tier of the authored cast, or someone invented. Established the three-tier cast, and that main character / side character / mob are writers' labels that gate nothing. Corrected the earlier claim that the player is an *anomaly*, and recorded what an anomaly actually was and why the term no longer distinguishes anyone. Closed the last of the player-facing open questions.

**v1.1** — Incorporated the prequel source material. Rewrote §4 (the Class Era) with the actual class mechanics: the selection ceremony at ten, tiered options, the per-class experience gradient, class influence over personality and physique, and the god-forsaken class. Added §19.1 establishing that the present day has no class system — only a player-applied word — which settles the open question about whether a starting life is a class. Clarified what distinguishes Continent Five now that no continent has classes. Added the prequel page under `narrative/prequel/` and the no-identity-modifier constraint to the economic layer.

**v1.0** — Rewritten in full. Added Part Two (the cosmology: the Class Era, the Artifact and equivalent replacement, the partition and the Line, one energy with five grammars, the Chimera and the break). Restructured the five story concepts into Part Three as the five continents, with system assignments. Added the convergence and second-playthrough design to Part Four, and the question of the player's relationship to the five protagonists. Added Part Nine on the implementation state, read from the repository. Added the dialogue-tier analysis. Consolidated and re-sorted all open questions, marking two as resolved. Retained every substantive claim from v0.1.

**v0.1** (4 December 2026) — First consolidated archive, assembled from recovered conversation material.
