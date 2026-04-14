# Probe scrimmages

## Definition

Match-like scrimmages where the player deliberately varies architectures across points to probe the opponent's responses and gather Layer 3 model data. Probe scrimmages treat each point as an experiment rather than as a win-loss event.

## Why it matters

Layer 3 opponent modeling develops through cue-outcome pairings. Cues come from watching the opponent respond to varied inputs. If you only deploy your preferred architecture, you only learn how the opponent responds to that architecture. Probe scrimmages expose the opponent to varied architectures to build richer models.

This is the training version of what elite players do in the early games of a tournament match — they deliberately show different looks to gather data before narrowing down.

## How probe scrimmages work

The player commits in advance to running different architectures across the scrimmage:

- Points 1-3: Run drive-heavy third shots.
- Points 4-6: Run drop-heavy third shots.
- Points 7-9: Mix based on the return quality.
- Points 10-12: Deploy tempo manipulations.

The point of the scrimmage isn't to win — it's to see how the opponent handles each architecture. After the scrimmage, the player reviews which architectures produced which opponent responses.

## Loops activated

- **Adaptation Loop** — probe scrimmages are the Adaptation Loop's training version. Each architecture deployment produces opponent-response data; the data updates the Layer 3 model; the model shapes future architectural choices.
- **Architecture Loop** — secondarily, the scrimmage also reveals which Layer 1 patterns need more development to execute the architectures.

## Sample protocol

A 30-minute probe scrimmage:

- Divide the scrimmage into four 7-minute blocks, each with a declared architecture focus.
- Play continuous points within each block.
- Between blocks, pause for 60 seconds to note what worked and what didn't.
- At the end, review notes and identify opponent tendencies across architectures.

The declared focus is important. Without it, the player drifts back to their default architecture, and the probing doesn't happen.

## Common failure modes

**Drifting to the preferred architecture.** The player commits to probing but keeps running their default when points get tight. The probe doesn't happen; the data doesn't get gathered.

**Probing without noting results.** The scrimmage runs with varied architectures, but the player doesn't track what happened. Data was gathered but not recorded.

**Probe scrimmages mistaken for tournament prep.** Probing is a learning format, not a results format. Playing probe scrimmages the week before a tournament can actually hurt results because the player is running less-optimized architectures deliberately.

**Probing in only one direction.** The player probes what architectures work against this opponent but doesn't probe what the opponent is doing. Probing should include paying attention to the opponent's architecture choices as well.

## Cross-links

- [Training README](README.md)
- [Layer 3 README](../04-opponent-modeling/README.md)
- [Adaptation Loop](../06-feedback-loops/adaptation-loop.md)
- [Live model updating](../04-opponent-modeling/live-model-updating.md)
- [Tendency profiles](../04-opponent-modeling/tendency-profiles.md)

## Sources

[Layer 3 README](../04-opponent-modeling/README.md); [Adaptation Loop](../06-feedback-loops/adaptation-loop.md).
