# Epistemology of Pickleball

## What "knowing" pickleball means at each level

Most sports knowledge bases organize by topic: strokes, strategy, rules, equipment. That structure assumes the reader already knows what level of knowing they're after. A beginner looking up "dink" and an elite player looking up "dink" are after very different things, but the topic-based wiki gives them the same page.

This wiki organizes by the layer of cognition being engaged. The same shot — a cross-court dink — shows up at every layer, and its meaning changes:

- At the **mechanical** layer, a dink is a set of body inputs: grip pressure, paddle face, contact point, weight transfer. You're learning to produce one.
- At the **perceptual** layer, a dink is part of a rhythm. Three cross-court dinks in a row have a shape, and you learn to feel when that shape is about to break.
- At the **architectural** layer, a dink is a placement decision. You're not dinking to survive; you're dinking to force a body position that opens a target two shots later.
- At the **modeling** layer, a dink is an experiment. You dink a specific spot to see how this specific opponent responds under pressure, and you update your mental model based on what you observe.
- At the **meta** layer, a dink is a plant. You dink a pattern early to create an expectation, so you can invert it later when the point matters.

Same shot. Five different things it can be. What layer you're operating at determines what the shot actually means.

## The five layers

The full framework comes from the two seed-research documents in this folder. The compressed version:

| # | Name | Tag | Loop | Bandwidth consumed |
|---|---|---|---|---|
| 0 | [Mechanical Encoding](../01-mechanical-encoding/README.md) | Compression Layer | REP → CHUNK → FREE | ~90% |
| 1 | [Pattern Recognition](../02-pattern-recognition/README.md) | Perceptual Layer | SEE → MATCH → PREDICT | ~60% |
| 2 | [Point Architecture](../03-point-architecture/README.md) | Construction Layer | DESIGN → EXECUTE → ADAPT | ~35% |
| 3 | [Opponent Modeling](../04-opponent-modeling/README.md) | Simulation Layer | OBSERVE → MODEL → EXPLOIT | ~20% |
| 4 | [Meta-Manipulation](../05-meta-manipulation/README.md) | Belief Layer | PLANT → CONDITION → INVERT | ~10% |

Bandwidth numbers are estimates of how much working memory is consumed by that layer at the moment it's being actively operated on. They're not literal percentages; they're a way to encode the felt cost. A beginner's mechanical layer eats everything. A pro's mechanical layer is nearly free, which is what makes the upper layers accessible.

## The governing principle

Each layer's automation frees bandwidth for the layer above. Each upper layer creates new demands on the layers below. Pressure reverses the flow — collapsing upper layers first.

This is three claims stacked:

1. **Upward**: when lower-layer chunks automate, freed bandwidth flows up. This is why reps matter. Not because your mechanics get "better" in isolation, but because automating them gives you access to layers above.
2. **Downward**: when you start operating at a higher layer, it creates new demands on lower ones. Point architecture demands mechanics you didn't know you needed. Opponent modeling demands pattern recognition you hadn't built. Development spirals — it's not linear.
3. **Collapse**: under pressure, bandwidth contracts. The upper layers lose their fuel first. You stop modeling your opponent, then you stop constructing points, then patterns dissolve, and eventually you're thinking about grip pressure again on a shot you've hit ten thousand times.

The collapse principle is the most important of the three. It's why pressure-proofing the base matters more than reaching for the top.

## Why this matters for how the wiki is built

The layer-based structure is load-bearing. Anything that reorganizes it — a "strokes" folder that collects dink, drive, drop, reset, roll in one place — breaks the epistemology, because those shots belong at different layers depending on what question you're asking.

The compromise the wiki makes:

- The five layer folders (`01` through `05`) are the spine. Every cognitive article lives in one of them.
- Raw ground-truth domains (equipment, rules, history, physiology) live in their own numbered sections *after* the spine. They're the material the cognitive layers compress, not the spine itself.
- Training (`09`) is cross-cutting. Every drill in `09` references which layer it develops and which loop it activates.

## What this wiki is not

This is not a how-to-play-pickleball guide. There are good ones elsewhere. This is a structured model of the cognitive progression from survival play to elite play, with the domain content organized to support that model.

If you want to know how to hit a dink, start at [`09-training/`](../09-training/README.md). If you want to know *what a dink is at the layer you're currently playing at*, start at the layer page you're working on.

## Sources

- [`seed-research-prose.md`](seed-research-prose.md) — original prose articulation
- [`seed-research-cognitive-map.md`](seed-research-cognitive-map.md) — formal model with loops and bandwidth
