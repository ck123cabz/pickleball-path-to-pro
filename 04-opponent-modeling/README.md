# Layer 3 — Opponent Modeling

**Tag**: Simulation Layer
**Loop**: OBSERVE → MODEL → EXPLOIT
**Bandwidth consumed**: ~20%

## Summary

You build and continuously update a real-time cognitive model of the specific humans across the net. Not "lefty" but "under pressure on the backhand side, they tend to flip inside-out rather than reset, and that tendency increases when they've lost two points in a row."

The seed prose describes it as running a simulation of the opponent's decision-making while simultaneously constructing your own point. That's literal. You have a mental submodel of each opponent, and you query it before deploying an architecture. The query is fast — you're not thinking "what will they do if I dink to their backhand?" in words, you're feeling the likely outcome as a shape you've already pre-computed.

The loop is observe → model → exploit. Every shot gives you data. The model updates. The next architecture deployment gets chosen based on the updated model. The cycle tightens across the match.

## What compresses at this layer

From the cognitive map:

- **Opponent tendency profiles** — how they play under pressure, when leading, when trailing. Each state gets its own submodel.
- **Emotional state as a variable** — their shot selection changes with mood. You track mood as a live input.
- **Partnership dynamics** — who's the decision-maker, what the trust level is, who takes the middle, who apologizes to whom when a point is lost.
- **Fatigue signatures** — how their movement and shot quality degrades as the match wears on. You watch for the signature, not the clock.
- **Adaptation speed** — how quickly they adjust to a pattern you show. This governs how long you can exploit a given read before they close it.

Notice the shift from Layer 2. Layer 2 chunks are about constructing rallies. Layer 3 chunks are about modeling humans. The game starts including *people* as a primary object.

## What becomes possible

Modeling means you're no longer playing "pickleball" — you're playing this match against these players. The architectures you deploy at Layer 2 become specific. A dink sequence that works against Player A fails against Player B, and you know this before the point starts because the model told you.

This is also the layer that opens [Layer 4 — Meta-Manipulation](../05-meta-manipulation/README.md). You can't manipulate beliefs you can't model. Once you're running submodels of your opponents, you can start editing those submodels on purpose.

## Recursion (feedback with adjacent layers)

Modeling recurses into Layer 2 by dictating which architectures to deploy. You don't build generic points anymore. You build points designed for this opponent's weak submodels.

It also recurses further down when the chosen architecture reveals a gap: "I need to play this specific angle against this specific opponent, and my precision isn't there yet." That pushes a demand all the way to Layer 0. The [Adaptation Loop](../06-feedback-loops/adaptation-loop.md) and [Architecture Loop](../06-feedback-loops/architecture-loop.md) are both active — the layers are chained.

Upward, Layer 3 feeds Layer 4. The Deception Loop is where manipulation edits the model your opponent has of you.

## Where players plateau

The trap is static modeling — building a profile in the first game and never updating it. This is a classic intermediate-player failure. You read your opponent early, find a weakness, and exploit it for two games. Then the opponent adapts, and your exploitation stops working, but your model hasn't updated, so you keep deploying architectures that no longer fit.

The fix is to treat the model as a live object. Every point is evidence. When the exploitation stops producing results, the first question isn't "am I executing poorly?" It's "has the opponent adapted, and is my model stale?"

A subtler trap: modeling one opponent and not the other in doubles. The weaker player is the obvious target, but the model of the stronger player determines whether your exploitation of the weaker player survives. If you're not modeling both, your Layer 3 is half-built.

## Subtopics

- [Tendency profiles](tendency-profiles.md) — how tendencies cluster by pressure state (leading, trailing, deuce)
- [Emotional state reading](emotional-state-reading.md) — body language, shot selection changes, recovery-time cues
- [Partnership dynamics](partnership-dynamics.md) — decision-making hierarchy, trust indicators, middle-ball ownership
- [Fatigue signatures](fatigue-signatures.md) — movement quality decay, shot-shape degradation, recovery gap expansion
- [Adaptation speed](adaptation-speed.md) — how fast your opponent reads your patterns, and how long you can exploit them
- [Live model updating](live-model-updating.md) — the discipline of treating the model as provisional
- [Doubles modeling](doubles-modeling.md) — modeling both opponents and the partnership between them

## Cross-links

- [Layer 2 — what modeling acts on (architectures to deploy)](../03-point-architecture/README.md)
- [Layer 4 — what modeling unlocks (manipulating beliefs)](../05-meta-manipulation/README.md)
- [Adaptation Loop](../06-feedback-loops/adaptation-loop.md)
- [Deception Loop](../06-feedback-loops/deception-loop.md)
- [Doubles Dynamics — modeling partnerships](../07-doubles-dynamics/README.md)

## Sources

- [`../00-foundations/seed-research-cognitive-map.md`](../00-foundations/seed-research-cognitive-map.md) — Layer 3 definition
- [`../00-foundations/seed-research-prose.md`](../00-foundations/seed-research-prose.md) — real-time opponent simulation
