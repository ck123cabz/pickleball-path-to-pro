# 06 — Feedback Loops

The five layers don't sit in isolation. They're coupled through named feedback loops, and the coupling is the reason the whole system is recursive rather than linear. Development doesn't climb the stack one rung at a time. It spirals — each layer generates demands on the layers below, and each layer's automation enables the layer above.

This section documents the five loops.

## The five loops

| # | Name | Layers | Direction | Role |
|---|---|---|---|---|
| 1 | [Compression Loop](compression-loop.md) | 0 ↔ 1 | productive | mechanics compress → patterns become visible → new mechanics get demanded |
| 2 | [Architecture Loop](architecture-loop.md) | 1 ↔ 2 | productive | patterns enable construction → construction demands new patterns |
| 3 | [Adaptation Loop](adaptation-loop.md) | 2 ↔ 3 | productive | modeling shapes architecture → deployment reveals new model dimensions |
| 4 | [Deception Loop](deception-loop.md) | 3 ↔ 4 | productive | manipulation plants beliefs → beliefs shape behavior → new data refines manipulation |
| 5 | [Collapse Loop](collapse-loop.md) | 4 → 0 | **destructive (governor)** | pressure decompresses chunks → bandwidth floods down → upper layers lose resources → regression cascade |

The first four are productive. They couple adjacent layers in a reinforcing cycle — development at one end feeds development at the other. The fifth is destructive. Under pressure, the whole stack collapses in a specific order from the top down, and the Collapse Loop documents why and in what sequence.

## Why the loops matter

Without the loops, the five-layer model would imply you practice Layer 0 until it's done, then move to Layer 1, and so on. That's wrong. Every loop means the layers are always being worked on in parallel, with the demand coming from different directions at different times.

A player mid-match might be operating primarily at Layer 3, but a gap in their opponent's model demands a specific architecture (Layer 2) that demands a specific pattern read (Layer 1) that demands a specific shot (Layer 0). All four layers are active, and the flow of demand is top-down in that moment. An hour later on the practice court, they're drilling the shot the gap revealed, and the flow is bottom-up.

The loops are what make the system recursive. They're also why the Collapse Loop is so dangerous: it runs the same recursion in reverse, and one weak Layer 0 chunk can pull the whole stack down.

## The system insight

From the seed research:

> The five loops form a closed recursive system. Every layer both enables and demands from every other layer. Development is never linear — it spirals.
>
> The Collapse Loop is the governor. If compression at the base isn't pressure-proof, the entire system is fragile.

Read that twice. It's the single most important claim in the whole wiki.

## Cross-links

- [Epistemology](../00-foundations/epistemology.md)
- [Seed research — cognitive map](../00-foundations/seed-research-cognitive-map.md)
- [Cognitive Science — working memory, decay, and bandwidth](../08-cognitive-science/README.md)
