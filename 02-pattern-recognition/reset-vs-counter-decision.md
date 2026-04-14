# Reset vs counter decision tree

## Definition

The pre-compiled decision about whether to absorb an incoming hard ball (reset) or redirect it with pace (counter-attack). The decision is made before contact, based on the shape of the incoming ball and the player's own position. At Layer 1 it's a perceptual chunk; at Layer 0 it's the mechanical execution of whichever side was chosen.

## Why it matters

Every hard ball at the kitchen line has this decision attached to it. Resets keep the rally alive neutrally; counters try to win the rally immediately. Choosing wrong in either direction costs points.

A player whose decision tree is well-chunked picks the right response automatically. A player whose tree is uncompressed either defaults to one choice (usually reset, out of caution) and misses counter opportunities, or defaults to the other (counter) and loses points to ambitious attempts that should have been resets.

## How the tree works

Top-level cue: **how high is the incoming ball at contact?**

- **Ball high (chest or above, over the kitchen).** Counter. The geometry supports an offensive hand. Resetting a chest-high ball wastes an offensive opportunity.
- **Ball medium (waist to chest).** Context-dependent. Both options viable; subcues decide.
- **Ball low (below waist).** Usually reset, sometimes roll-counter if the player has that chunk.

Subcues when the ball is medium-height:

- **Opponent position.** Well-positioned opponent at the kitchen line favors reset (counter has low conversion). Opponent recovering, mid-transition, or off balance favors counter.
- **Your own balance.** You're balanced and set — counter viable. You're moving or off balance — reset is safer.
- **Shot speed.** Extreme-pace incoming shots are hard to counter cleanly; reset absorbs them. Moderate-pace shots allow counters.
- **Court position.** You're at the kitchen line — both options work. You're in the transition zone — reset strongly favored.

The whole tree has to run in the few hundred milliseconds between the opponent contacting and you contacting.

## What becomes possible

A compressed decision tree unlocks resilience under pressure. The player stops defaulting to one side and makes the right choice per ball. Over a long match, the right-choice rate compounds into a significant point differential.

At Layer 2, the decision tree enables integrated defensive-offensive architecture. You can construct points that use resets as setups (slow the tempo, wait for a better ball) or counters as finishes (kill the ball when the geometry allows).

## Common failure modes

**Reset everything.** The player defaults to reset regardless of the ball. Survives well but wins few hands battles and misses counter opportunities.

**Counter everything.** The player defaults to counter. Wins hands battles but also gives up easy points on balls that should have been reset.

**Tree runs too slowly.** The player knows the right answer but calculates it after contact. The decision is correct but too late.

**Tree breaks under fatigue.** Late in matches, the tree defaults to one side (usually reset) because the decision-making process got too expensive to run. Layer 0 bandwidth has pulled up into Layer 1 decision-making time.

## Training implications

The decision tree is trained through mixed-pace drills where the feeder varies the incoming ball height and pace randomly. The player has to make the reset-vs-counter choice on each ball. Single-pace drills train one side of the tree but not the decision itself.

## Cross-links

- [Layer 1 — Pattern Recognition](README.md)
- [Reading body geometry](reading-body-geometry.md)
- [Reset](../01-mechanical-encoding/strokes/reset.md)
- [Volley](../01-mechanical-encoding/strokes/volley.md)
- [Roll](../01-mechanical-encoding/strokes/roll.md)

## Sources

[Seed research — cognitive map (Layer 1 chunks include "Reset vs counter-attack decision trees")](../00-foundations/seed-research-cognitive-map.md)
