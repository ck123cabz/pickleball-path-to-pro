# Tendency profiles

## Definition

A structured mental model of a specific opponent's behavioral tendencies, organized by situation. A tendency profile isn't "they play aggressively" — it's "under pressure on the backhand side, they flip inside-out rather than reset, and this tendency increases when they've lost two points in a row," to borrow the seed research's example.

## Why it matters

Generic opponent reads are nearly useless at the upper levels. Every pro-level player has both a "leading" and "trailing" version of their game, a "confident" and "tentative" version, a "rested" and "fatigued" version. A profile that collapses all of these into a single "they play X way" is systematically wrong about half the time.

The tendency profile is the Layer 3 chunk that holds opponent behavior at the right level of granularity — behavior conditional on situation, not unconditional.

## How profiles are built

A profile has multiple dimensions, each conditional on a trigger:

- **Under pressure tendencies.** What do they do on 8-8 points, on ad points, on game points? Often very different from their default play.
- **When leading tendencies.** Expansion or contraction? Some players open up when ahead; others play safer.
- **When trailing tendencies.** Desperation shots, or disciplined rebuilding? This dimension tells you whether a lead is holding.
- **First-ball tendencies vs extended-rally tendencies.** Some players are dangerous early but lose structure over long points; others are the opposite.
- **Specific shot preferences under specific conditions.** "Prefers the forehand roll to the backhand reset whenever the ball is below the net" is an example at the right granularity.

Each dimension is a conditional mapping from situation to likely behavior. The chunk integrates these into a coherent multi-dimensional model.

## What becomes possible

A well-formed tendency profile unlocks deployment of specific architectures (Layer 2) against specific situations. You don't run your "favorite cross-court pattern" against every pressure situation; you run the pattern that exploits the profile's response to the current pressure state.

At Layer 4, the profile also tells you what manipulations will work. Opponents whose profile shows strong pattern-greed are easier to plant-and-invert. Opponents with read-cautious profiles require different manipulation channels (emotional, partnership dynamics).

## Common failure modes

**Unconditional profile.** The player collapses all situations into a single "they play X" summary. Half the profile's predictive power vanishes.

**Profile dimensions missing.** The player has pressure tendencies but not trailing tendencies (or vice versa). Half the picture.

**Profile from one match generalized to all matches.** The player's model of an opponent was built in a specific match context and doesn't update when the context changes.

**Profile over-confident from small sample.** The player has seen three points from an opponent and already has a strong profile. Noise dominates signal.

## Training implications

Tendency profiles are built through deliberate post-point review and note-taking. A player who writes down what an opponent did in specific situations (even a few quick notes after a match) builds the profile library faster than one who relies on memory alone.

## Cross-links

- [Layer 3 — Opponent Modeling](README.md)
- [Emotional state reading](emotional-state-reading.md)
- [Live model updating](live-model-updating.md)
- [Adaptation Loop](../06-feedback-loops/adaptation-loop.md)

## Sources

[Seed research prose — real-time mental model example](../00-foundations/seed-research-prose.md); [Seed research cognitive map (Layer 3 chunks include "Opponent tendency profiles")](../00-foundations/seed-research-cognitive-map.md)
