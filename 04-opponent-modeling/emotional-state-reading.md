# Emotional state reading

## Definition

Tracking the opponent's emotional state in real time and using it as an input to their likely shot selection and execution quality. Emotional states include frustration, confidence, focus, tilt, over-confidence, and fatigue-induced mood shifts. The chunk integrates these as live variables rather than static attributes.

## Why it matters

Shot selection and execution both degrade under negative emotional states. A frustrated opponent chooses worse shots and executes them less cleanly. A confident opponent chooses more ambitious shots and executes them better. Reading the state lets you predict both the choice and the execution quality.

This chunk extends tendency profiles by adding a live-dynamic dimension. The tendency profile says what the opponent usually does in a given situation; the emotional state says what they're about to do in this specific situation based on their current mood.

## How emotional state reads work

Cues to track:

- **Between-point body language.** Slumped shoulders, aggressive paddle slaps on the ground, avoiding eye contact with partner — all emotional state signals.
- **Partner interaction.** Teams that go quiet between points after losing one are usually tilting together. Teams that communicate actively are usually still engaged.
- **Shot selection shift.** An opponent who was playing disciplined and starts swinging for winners has changed emotionally, not just strategically.
- **Execution quality shift.** A 5% drop in shot quality on their normal shots signals loss of focus.
- **Time between points.** Rushed between-point rhythm often signals frustration; deliberately slow rhythm often signals composure.

The chunk is reading these as integrated signals about current state, not as isolated observations.

## What becomes possible

Emotional state reading unlocks pressure-application architecture. You can identify when an opponent is tilting and deploy architectures that exploit their degraded shot selection. You can also recognize when an opponent has composed themselves and back off from risk-taking since their execution is rising.

At Layer 4, emotional state is a manipulation target. You can deliberately apply emotional pressure (pace changes, body language, small delays) to push the opponent into a less functional state.

## Common failure modes

**Reading state but not using it.** The player notices the opponent is tilting and still runs their default architecture. The observation produces no adjustment.

**Projecting emotional state.** The player assumes the opponent feels what they'd feel in the situation. Different players handle the same situation differently; projection leads to wrong reads.

**Focusing only on negative states.** Tilt and frustration get read; composure and confidence don't. Incomplete picture.

**Own-state interference.** The player's own emotional state contaminates the read of the opponent's. A frustrated player tends to see frustration in opponents whether it's there or not.

## Training implications

Emotional state reading is trained through video review with attention on between-point behavior, not just shots. Coaches reviewing matches with players often point out state cues the player missed. Live practice builds the chunk faster if a third-party observer can annotate state shifts in real time.

## Cross-links

- [Layer 3 — Opponent Modeling](README.md)
- [Tendency profiles](tendency-profiles.md)
- [Fatigue signatures](fatigue-signatures.md)
- [Emotional manipulation (Layer 4)](../05-meta-manipulation/emotional-manipulation.md)
- [Trust erosion (Layer 4)](../05-meta-manipulation/trust-erosion.md)

## Sources

[Seed research cognitive map (Layer 3 chunks include "Emotional state as a variable affecting shot selection")](../00-foundations/seed-research-cognitive-map.md)
