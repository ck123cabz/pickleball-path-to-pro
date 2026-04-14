# Live model updating

## Definition

The discipline of treating the opponent model as a live, revisable object rather than a fixed picture. Every point is evidence; the model should incorporate new evidence continuously rather than being locked in after the first few points.

## Why it matters

The Layer 3 bottleneck from the seed research is static modeling — building a profile early and never updating it. Live model updating is the discipline that prevents this failure. Without it, the player's Layer 3 degrades over the course of a match as the opponent adapts and the player's model stays frozen.

Live updating is especially important against fast-adapting opponents. Their game changes across the match; a static model becomes progressively wrong, and the architectures built on it become progressively less effective.

## How live updating works

Practical mechanics:

- **Treat each point as evidence.** After each point, the model updates slightly. Not a wholesale rewrite, but a small adjustment based on what happened.
- **Separate execution noise from pattern change.** An opponent missed a shot; is their pattern the same and they just missed, or has the pattern changed and the miss was part of a new pattern? The update depends on which.
- **Confidence-weighted updates.** Early in the match, updates happen fast (low confidence in the model means high responsiveness to new data). Late in the match, updates should be slower (high confidence from a larger sample; noise shouldn't overwhelm signal).
- **Explicit "model check" moments.** Between games or at long side changes, review the model explicitly. Is it still predicting well? What's changed? Updating under pressure is hard; using breaks for deliberate review is easier.

The chunk is the combination of ongoing passive updates and periodic active reviews.

## What becomes possible

Live model updating unlocks sustained Layer 3 effectiveness across a full match. Without it, Layer 3 is most useful in the first game and progressively degrades. With it, Layer 3 remains tuned throughout.

It also unlocks the ability to recognize when your own patterns have been read. If the opponent starts defending a pattern you've been running, that's evidence your model of them as a "slow adapter" may need revision, which changes how you should sequence your attacks.

## Common failure modes

**Freezing the model.** The classic static-modeling failure. The player built the model early and stops updating. The model becomes stale.

**Over-updating from noise.** A single missed shot is not a pattern change. Updating too aggressively on small samples produces a model that's actually worse than a stable one.

**Updating only on losses.** The player updates after lost points but not after won points. Both directions are evidence; only updating from one produces an asymmetric, biased model.

**Updating without noticing.** The model is changing implicitly but the player isn't aware of the change. This can work, but explicit model review often catches errors that implicit updating misses.

## Training implications

Live model updating is trained through match play with explicit post-point verbalization. The player says, out loud or in thought, what they now believe about the opponent based on the last point. This makes the update explicit rather than implicit, which builds the habit.

## Cross-links

- [Layer 3 — Opponent Modeling](README.md)
- [Tendency profiles](tendency-profiles.md)
- [Adaptation speed](adaptation-speed.md)
- [Adaptation Loop](../06-feedback-loops/adaptation-loop.md)

## Sources

[Seed research cognitive map (Layer 3 bottleneck: "The trap is static modeling")](../00-foundations/seed-research-cognitive-map.md)
