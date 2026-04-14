# Third shot design

## Definition

The architectural choice about what to hit on the third shot of a rally (the shot the serving team plays after the return of serve). The choice is between a drop (soft, into the kitchen), a drive (fast, deep), or a hybrid (a driven drop that splits the difference). Third shot design is the highest-leverage Layer 2 decision in the game.

## Why it matters

The third shot determines whether the serving team gets to the kitchen line or gets stuck in the transition zone. The kitchen line is where points are won; the transition zone is where the team without position loses points. The serving team starts with a structural disadvantage (they're at the baseline), and the third shot is their mechanism for neutralizing that disadvantage.

A player without third-shot design runs whatever default they've drilled most. A player with it makes a live architectural decision every time.

## Design inputs

The third-shot choice depends on multiple inputs:

- **Return quality.** A short, weak return invites a drive. A deep, well-placed return nearly forces a drop.
- **Returner position.** A returner already at the kitchen line favors a drop (can't be attacked easily). A returner still moving forward allows a drive into their transition state.
- **Returner's apparent expectation.** An opponent clearly ready to absorb a drop might be vulnerable to a drive; an opponent clearly expecting pace might be exposed by a drop.
- **Your own drop vs drive reliability under current conditions.** Wind, court surface, fatigue — all affect which shot is more reliable right now.
- **Match context.** Up a game, down a game, critical point. The right shot tactically might be the lower-variance option rather than the higher-expected-value one.

The chunk integrates these into a fast decision before the ball arrives.

## What becomes possible

Third-shot design unlocks the full Layer 2 architecture of the serving team's game. Design-capable players can shape each point from the very first shot they control. Non-design players run the same third shot and hope the opponent cooperates.

It also unlocks opponent-specific adaptation. Some opponents struggle with drops; others struggle with drives. The design process selects whichever one exploits the specific opponent.

## Common failure modes

**Default-only.** The player always drops or always drives. Against opponents who've read this, the serving team's third shot becomes a liability rather than an equalizer.

**Drive when drop was called for.** The returner is at the kitchen line ready to volley; the drive arrives into a prepared defender and produces a volley that the serving team can't handle in transition.

**Drop when drive was called for.** The return was short and attackable; the drop wastes the opportunity by handing the ball back to the returner softly.

**Changing choices mid-stroke.** The player prepares for a drop and switches to a drive (or vice versa) during the backswing. Produces a botched stroke that's neither a clean drop nor a clean drive.

## Training implications

Third-shot design is trained through scenario-based drills where the returner varies the return quality randomly. The third-shot hitter has to choose the right shot based on the return, not on a prescribed script. Drills with fixed return quality train one choice but not the decision.

## Cross-links

- [Layer 2 — Point Architecture](README.md)
- [Drop](../01-mechanical-encoding/strokes/drop.md)
- [Drive](../01-mechanical-encoding/strokes/drive.md)
- [Return](../01-mechanical-encoding/strokes/return.md)
- [Transition zone construction](transition-zone-construction.md)

## Sources

[Layer 2 README](README.md)
