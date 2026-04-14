# Shot sequences as plays

## Definition

Pre-designed multi-shot sequences with a specific terminal goal, held in mind during execution, and adapted based on opponent response. The seed research uses the basketball-set analogy: a play is a pattern of actions with branching responses, not a script.

## Why it matters

Without pre-designed sequences, the player is always solving the current ball. With them, the player executes the current ball in service of shots three or four moves ahead. This is the defining shift from reactive to architectural play — it's what Layer 2 fundamentally *is*.

Plays also let the player use specific opponents' weaknesses systematically. A generic player hits good shots hoping they lead somewhere. A play-running player has specific sequences designed to expose specific weaknesses.

## How plays work

A play has four parts:

- **Entry condition.** When is this play run? After the return of serve, after a successful speed-up defense, on the opponent's serve, etc. The entry tells you when to call it.
- **Primary sequence.** The main line of shots. For example: deep return, follow return into the transition zone, drop third shot, reset to the backhand, attack the floater at shot five.
- **Branch points.** Where does the opponent's response change the path? If shot three lands short, branch into aggressive; if it lands well, continue soft; if the opponent attacks, pivot to defensive reset play.
- **Terminal shot.** What's the play trying to produce? An attackable floater? A wide ball that opens the middle? A body position that forces a specific response?

A compressed play chunk includes all four. A player who only knows the primary sequence ("drive-drop-attack") runs the play when the opponent doesn't cooperate and produces errors.

## What becomes possible

Plays unlock coordinated decision-making. Instead of evaluating each shot in isolation, the player evaluates each shot as part of a sequence. Bandwidth drops because the sequence is pre-compiled.

Plays also enable scouting-based preparation. You can design plays specifically for an upcoming opponent's weaknesses. Without plays, scouting produces generic observations; with plays, scouting produces specific sequences to run.

## Common failure modes

**Rigid play execution.** The play runs as a script rather than as a branching tree. The opponent's response gets ignored, and the play fires into an unsuitable situation. See the Layer 2 bottleneck: "Players plateau here when they build rigid sequences."

**Too many plays.** The player has a library of 15 plays and can't retrieve the right one fast enough. A handful of well-drilled plays outperform many poorly-drilled ones.

**Plays without terminal shots.** The player runs a sequence without a specific goal. The sequence executes, but nothing resolves — the rally continues without the structural advantage the play was supposed to produce.

**Plays that don't branch.** The opponent's shot three breaks the primary sequence; the player has no Plan B. The play isn't compressed as a tree, only as a line.

## Training implications

Plays are trained by drilling each play end-to-end, including the branches. Cooperative drills where the partner simulates the range of opponent responses (not just one) build the branching dimension. Playing against a wall or a machine builds only the primary sequence and leaves the branches uncompressed.

## Cross-links

- [Layer 2 — Point Architecture](README.md)
- [Geometric pressure chains](geometric-pressure-chains.md)
- [Tempo manipulation](tempo-manipulation.md)
- [Branch point drilling](../09-training/branch-point-drilling.md)
- [Architecture Loop](../06-feedback-loops/architecture-loop.md)

## Sources

[Seed research — cognitive map (Layer 2 chunks include "Shot sequences as 'plays' (like basketball sets)")](../00-foundations/seed-research-cognitive-map.md)
