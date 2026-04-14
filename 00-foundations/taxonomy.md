# Taxonomy

How the sections of the wiki relate to the five-layer cognitive spine, and why some topics sit inside the spine while others sit beside it.

## The spine

Sections `01` through `05` are the layers. Section `06` is the loops that couple them. Together, `01`–`06` form the cognitive model of elite pickleball.

```
01 Mechanical Encoding   ─┐
02 Pattern Recognition    │
03 Point Architecture     ├── THE SPINE (cognitive model)
04 Opponent Modeling      │
05 Meta-Manipulation     ─┘
06 Feedback Loops         ── how the spine is wired together
```

Anything cognitive lives in the spine. If you're writing a page about reading body geometry before contact, it belongs in `02`. If you're writing about tempo manipulation, it belongs in `03`. If you're writing about how trust erodes in an opponent partnership, it belongs in `05`. The layer determines the folder.

## Beside the spine

Sections `07` through `15` sit alongside. They're not themselves cognitive layers; they're either adjacent structures (doubles), underlying science (cognitive science, physiology), supporting material (training, equipment, rules), or reference (history, glossary, figures).

```
07 Doubles Dynamics      ── parallel cognitive map, two brains merged
08 Cognitive Science     ── chunking theory, bandwidth, decay under pressure
09 Training              ── how to develop each layer (cross-cuts the spine)
10 Equipment             ── paddles, balls, surfaces
11 Rules & Format        ── rally scoring, tournaments, ratings
12 History & Culture     ── origin, tours, personalities
13 Physiology            ── movement, injury, conditioning
14 Glossary              ── flat lookup
15 Figures               ── people worth knowing
```

Doubles gets its own section because it's not a sixth layer — it's a parallel cognitive map running between two players. Everything in `01`–`05` applies to doubles, but doubles adds a dimension (shared chunks, partnership dynamics) that doesn't live cleanly inside any single layer.

Training is the only cross-cutting section. A given drill might develop Layer 0 mechanics while also exercising the Compression Loop. That's fine. Training pages reference multiple layers and loops by design.

## Why cognitive science sits outside the spine

Section `08` holds the underlying theory — chunking from cognitive psychology, working memory models, skill acquisition research. It's *about* the spine but not *of* the spine. The spine is a pickleball-specific model; section `08` explains the general principles that justify why the spine works.

A page on "what chunking is" lives in `08`. A page on "what specifically chunks at Layer 1 in pickleball" lives in `02`. The split keeps each section honest about its scope.

## Why equipment is a minor section

Equipment matters, but it's the smallest cognitive variable in the whole system. A new paddle changes sweet spot and swing weight. It doesn't change how patterns chunk or how opponents get modeled. Section `10` exists to cover equipment where it genuinely affects play (spin generation, hand-speed tradeoffs, ball bounce differences), not as a product review index.

## Where a given topic lives

When in doubt, ask which layer the topic primarily engages:

- "What grip do I use for a dink?" → `01-mechanical-encoding/`
- "How do I recognize a speed-up coming?" → `02-pattern-recognition/`
- "How do I build a point that ends in an Erne?" → `03-point-architecture/`
- "How do I tell if my opponent is tilting?" → `04-opponent-modeling/`
- "How do I bait my opponent into expecting a speed-up?" → `05-meta-manipulation/`
- "How do chunks form in the first place?" → `08-cognitive-science/`
- "What drill builds better dinks under pressure?" → `09-training/`

A topic can appear in multiple places if it genuinely lives at multiple layers, but each page should have a primary home, and the others should be cross-links back to it.

## Naming conventions

- Folders use numeric prefixes (`01-`, `02-`, ...) so they sort in reading order.
- Files within a folder don't need prefixes unless reading order matters.
- Kebab-case for multi-word filenames.
- README.md is always the folder index.
- Cross-links use relative paths.
