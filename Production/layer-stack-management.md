# Layer Stack Management

Status: **Official / Verified / Reference**

## Purpose
Describe deterministic layer ordering, ownership, naming, parenting, matte relationships, adjustment layers, and generated-system isolation.

## Official sources
- After Effects scripting guide: https://ae-scripting.docsforadobe.dev/
- AVLayer match names: https://ae-scripting.docsforadobe.dev/matchnames/layer/avlayer/

## Stack zones
| Zone | Typical layers | Notes |
|---|---|---|
| Controllers | `CTRL_*` nulls | Locked/shy where appropriate; never hidden from automation audits. |
| Cameras/lights | `CAM_*`, `LGT_*` | Parent to rig nulls; keep above visual systems for readability. |
| Foreground systems | subject/type/particles | Organized by scene intent. |
| Matte systems | `MATTE_*` | Adjacent to dependent layers or isolated precomp. |
| Adjustment/global | `ADJ_*` | Final transforms, color, glow, grain. |
| Background | `BG_*`, `PC_BG_*` | Bottom of visual stack. |

## API reference
Use `Layer.moveBefore()`, `Layer.moveAfter()`, duplication, parenting, track matte APIs, blending-mode enums, and explicit timing (`inPoint`, `outPoint`, `startTime`).

## Production usage
- Generate layers into named zones, then reorder once at the end.
- Record ownership in layer comments/markers if rebuilds must update existing systems.
- Avoid expression references to layer index; use names or controller references.

## Limitations
Layer indices are 1-based and change after insert/remove/move operations. Track matte behavior can be version-sensitive, so validate in the target host.

## Common mistakes
- Moving layers during iteration while holding stale index assumptions.
- Placing adjustment layers above controllers and accidentally affecting guide solids.
- Combining mattes and sources in distant stack locations.

## Related topics
- [Layers API](../ExtendScript/objects/Layers.md)
- [Composition architecture](composition-architecture.md)
