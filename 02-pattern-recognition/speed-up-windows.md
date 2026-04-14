# Speed-up windows

## Definition

Brief moments during a soft exchange when an opponent's body position or shot shape makes a speed-up attempt viable. The window opens based on specific cues — a slightly high dink, a high contact point for the opponent, a body shift that exposes an attackable line — and closes quickly.

## Why it matters

Speed-ups are the main mechanism for converting soft kitchen-line exchanges into offense. A player who reads speed-up windows converts those moments into attack opportunities; a player who doesn't either attacks at the wrong moment (into a well-covered ball) or defers attack entirely (and loses points to the opponent's speed-ups).

Speed-up window reading is also the defensive side of the same chunk. If you can recognize when the opponent's window opens to *you*, you can close it — by adjusting your dink, your position, or your anticipation.

## How it works

Window opening cues:

- **Ball contact above net height for the opponent.** A ball the opponent contacts above the net tape is nearly always attackable. This is the most reliable cue.
- **Opponent body slightly off balance.** A scrambling opponent often can't defend a sudden pace change; their ready position for volleys is compromised.
- **Opponent in the middle of recovery.** Between shots, there's a moment when their paddle is low or they're stepping; a well-timed speed-up catches them mid-transition.
- **Opponent's partner out of position.** In doubles, a speed-up at the line between players is attackable when the team's positioning has drifted.

Window closing cues:

- **Ball contact below net height.** Rolling attacks are still possible, but flat speed-ups are high-risk.
- **Opponent's paddle up, weight forward, settled.** The opponent is ready to block and counter. Speed-up just hands them the point.

The chunk is the rapid recognition of these cues integrated into a single read.

## What becomes possible

Compressed window recognition unlocks the speed-up-as-architecture choice at Layer 2. You don't just attack when you feel like it; you attack when the window is open. This dramatically improves the conversion rate of attacks into points.

At Layer 3, window recognition extends to opponent-specific patterns. Some opponents consistently open windows at specific moments (say, after their own cross-court dink). The model tracks this, and the attack becomes patterned.

## Common failure modes

**Attacking when the window isn't open.** The most common error. The player feels like they should attack and doesn't wait for the cue. Produces errors and easy counter-points for the opponent.

**Missing windows while they're open.** The player has the cues available but doesn't recognize them in time. Attackable floaters get dinked back. Half a chunk.

**Recognizing windows only on the forehand side.** Backhand-side window recognition often lags. The player attacks forehand opportunities but dinks the same opportunity on the backhand side.

**Window cues memorized but not chunked.** The player knows what the cues are intellectually but processes them slowly in real time. The chunk isn't yet automatic.

## Training implications

Window recognition is trained through scrimmage play with post-point review. After each point, the player articulates whether a speed-up was on or off, and verifies against video if available. This explicit review accelerates the chunking.

## Cross-links

- [Layer 1 — Pattern Recognition](README.md)
- [Reading body geometry](reading-body-geometry.md)
- [Reset vs counter decision](reset-vs-counter-decision.md)
- [Roll](../01-mechanical-encoding/strokes/roll.md)
- [Volley](../01-mechanical-encoding/strokes/volley.md)

## Sources

[Seed research — cognitive map (Layer 1 chunks include "Speed-up timing windows after body shifts")](../00-foundations/seed-research-cognitive-map.md)
