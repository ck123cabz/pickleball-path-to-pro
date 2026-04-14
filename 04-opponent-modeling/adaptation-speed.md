# Adaptation speed

## Definition

How quickly an opponent reads your patterns and adjusts to counter them. Adaptation speed is the temporal dimension of opponent modeling — it determines how long a given exploitation will work before the opponent closes it.

## Why it matters

Every pattern you exploit will eventually be read and countered by a competent opponent. Adaptation speed tells you how long you have. A slow-adapting opponent gives you a whole game to exploit the same pattern; a fast-adapting opponent closes it in three points.

Knowing the adaptation speed shapes your architectural sequencing. Against slow adapters, you can over-exploit a single pattern for sustained gain. Against fast adapters, you need to rotate patterns proactively before they're read.

## How adaptation speed reads work

Cues:

- **Speed of position adjustment after losing a point.** Does the opponent recognize what happened and shift position on the next point, or do they play the same way as before? Fast adjustment signals fast adaptation.
- **Partnership communication after losing to a pattern.** Pairs that discuss the pattern between points adapt faster than pairs that don't.
- **Experimentation after early losses.** Opponents who try new things after losing a few points adapt faster than opponents who stick to their default play.
- **Specific adjustments vs generic ones.** Specific adjustments (shifting cross-court coverage after being beaten cross-court twice) signal faster adaptation than generic adjustments (playing more conservatively).

The chunk integrates these cues into an estimate of how long the current exploitation will last.

## What becomes possible

Adaptation speed reading unlocks proactive pattern rotation. Against a fast adapter, you run pattern A for a couple of points, switch to pattern B before they read A, then rotate back to A later after they've had time to stop pattern-defending A specifically.

Against a slow adapter, you can commit to a single pattern longer, exploiting it for more points before rotation becomes necessary. This also frees bandwidth — fewer pattern changes to execute.

## Common failure modes

**Over-exploiting a fast adapter.** The player runs their exploitation too many times; the opponent adapts; the exploitation starts failing; the player keeps running it out of inertia. Classic static-modeling failure extended to adaptation speed.

**Under-exploiting a slow adapter.** The player rotates patterns proactively against an opponent who wouldn't have adapted anyway. Wastes bandwidth.

**Mis-reading adaptation speed.** The player assumes fast adaptation but it's actually slow (or vice versa). Architectural pacing is wrong.

**Reading only the first-order adaptation.** The opponent adapted to pattern A; the player switches to B. The opponent adapts to B. The player switches back to A, but the opponent has already anticipated the rotation and closed A too. Fast adapters adapt to the rotation itself.

## Training implications

Adaptation speed reads are trained through repeated matches against the same opponents, with explicit note-taking about how many points they took to adapt to specific patterns. A library of adaptation-speed estimates builds over many matches, not one.

## Cross-links

- [Layer 3 — Opponent Modeling](README.md)
- [Live model updating](live-model-updating.md)
- [Tendency profiles](tendency-profiles.md)
- [Adaptation Loop](../06-feedback-loops/adaptation-loop.md)
- [Deception Loop](../06-feedback-loops/deception-loop.md)

## Sources

[Seed research cognitive map (Layer 3 chunks include "Adaptation speed (how quickly they adjust to your patterns)")](../00-foundations/seed-research-cognitive-map.md)
