# Economic layer

**State: specified, not built.** Converts validated contribution into reward and economic leverage.

## Mana

**Mana** is the internal accounting unit for validated contribution. At this stage it is conceptual and explicitly **not** a tradeable token. The question it exists to answer: can economic units be issued in proportion to useful productive activity without runaway inflation and without rewarding meaningless repetition?

> **The core rule: measurement precedes monetisation.** A token cannot fix a broken valuation mechanism. If the system rewards activity rather than useful output, participants will optimise for the metric instead of improving the world.

Nothing here should be monetised until the accounting layer has been shown to price honestly under adversarial pressure.

## Contribution categories

Recorded design categories, not a finalised scoring formula:

| Category | What it credits |
|---|---|
| **Direct** | Producing a useful output or supplying a needed resource |
| **Forecasting** | Correctly anticipating future demand, shortages or state change |
| **Downstream stabilisation** | Preventing a bottleneck or reducing disruption in dependent production |
| **Reserve stress** | Relieving pressure on scarce or strategically important reserves |
| **Transformation** | Converting raw inputs into more useful intermediate or finished goods |

The reward structure should pull players beyond repetitive low-order activity: gathering is a contribution, processing is a greater one, resolving a bottleneck can be greater still — **without assuming that complexity alone means usefulness.**

## Loans and capital

Implemented in the accounting layer as authored simulation state: principal, interest, term, deterministic servicing, and a default that costs reputation through propagation. The model negotiating a deal may move only the numbers, inside authored bounds, and the simulation clamps and enforces them.

## What must be tested

- Do participants respond productively to rewards?
- Does issuance create inflation?
- Do markets stay stable?
- **Can the scoring be gamed?** Cheating and metric gaming are treated as real problems, not something to wave away. The system must distinguish genuine improvement from activity designed to manipulate the accounting model, and must track economic consequences rather than counting events.

## Open

Exact weights, thresholds, decay rules, reward caps, issuance curves and anti-exploit mechanisms. None of these should be fixed before the world layer can produce a varied enough set of problems to test them against.
