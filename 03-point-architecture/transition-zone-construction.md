# Transition zone construction

## Definition

Architectural choices about how to play points while one or both players are in the transition zone (the area between baseline and kitchen line). Transition-zone construction covers the serving team's advance after the third shot, the receiving team's holds and drops from mid-court, and the mid-rally choices when one team gets pushed back.

## Why it matters

The transition zone is where points are structurally most unstable. Neither kitchen-line advantage nor baseline advantage applies. The team that navigates the zone better gets to the kitchen line first; the team that navigates it worse either stays stuck or pops up a ball that gets attacked.

Construction in the transition zone is different from construction at the kitchen line. Shots are hit from less stable positions; options are constrained by time pressure; the next positional goal is explicit (reach the kitchen line) rather than open-ended.

## How it works

Key transition-zone architecture patterns:

- **Drop-and-advance.** Serving team: after a good drop, move forward in balance, stop-and-split on opponent contact. The sequence is a pre-designed positional migration.
- **Reset-and-rebuild.** A team that's been attacked and pushed back uses a reset to return to neutral, then rebuilds toward the kitchen line. Often takes multiple shots.
- **Drive-and-follow.** Instead of dropping, the serving team drives the third shot and follows behind it to attack any weak return. Higher variance, higher reward if the drive's followup position is correct.
- **Absorb-and-pause.** When caught in transition, absorb the ball softly and pause rather than advancing. Wait for a better ball to advance on. Breaks the usual "always advance" instinct.

Each of these is a design pattern. The chunk is knowing which one applies to the current situation.

## What becomes possible

Transition-zone construction unlocks survival and conversion from positions that would otherwise be lost. Without it, any time the team gets pushed back to mid-court, the rally is effectively over. With it, the mid-court becomes a place to construct from rather than just escape from.

This also unlocks Layer 3 opponent modeling at the transition-zone level. Some opponents rush the net after their third shot (exploitable with a low ball at their feet); some stop too early (exploitable with a deeper drive); some absorb fine but can't accelerate back out of the zone. Different opponents have different transition-zone weaknesses.

## Common failure modes

**Running through contact.** The single biggest transition failure. The player is advancing so hard they can't stop to hit a balanced shot. The shot sails up; the attack follows.

**Freezing in the zone.** The player gets to mid-court and stays there. No further advance, no retreat, no construction. Eventually they get attacked at the feet.

**Advancing on a bad ball.** The player's own shot was defensive or popped up. Advancing into the opponent's attack window makes the attack worse.

**Not using the reset-and-rebuild pattern.** A player pushed back assumes the rally is lost and either goes for broke or concedes. The construction that rebuilds from mid-court isn't in their library.

## Training implications

Transition-zone construction is best trained through full-point scrimmages where the serving team is required to execute a specific sequence (drop, advance, split-step, play). Drills that only cover one shot don't build the full construction chunk.

## Cross-links

- [Layer 2 — Point Architecture](README.md)
- [Transition zone footwork](../01-mechanical-encoding/footwork/transition-zone-footwork.md)
- [Third shot design](third-shot-design.md)
- [Reset as architecture](reset-as-architecture.md)
- [Drop](../01-mechanical-encoding/strokes/drop.md)

## Sources

[Layer 2 README](README.md)
