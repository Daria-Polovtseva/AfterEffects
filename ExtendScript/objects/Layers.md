# Layer, AVLayer, ShapeLayer, TextLayer, CameraLayer, and LightLayer

Status: **Official / Verified / Reference**

## Purpose
Layers are ordered timeline objects in a `CompItem`. They carry transform properties, sources, effects, masks, parenting, timing, switches, 3D state, text/shape data, cameras, and lights.

## Official sources
- Scripting Guide layer section: https://ae-scripting.docsforadobe.dev/
- AVLayer match names: https://ae-scripting.docsforadobe.dev/matchnames/layer/avlayer/

## Compatibility
Layer subclasses and renderer-dependent properties differ by AE version and comp renderer. Always test `canSetExpression`, property existence, 3D support, and installed effects.

## API reference
| Object | Inheritance | Key properties | Key methods | Production usage |
|---|---|---|---|---|
| `Layer` | base | `name`, `index`, `inPoint`, `outPoint`, `startTime`, `parent`, `enabled`, `solo`, `locked` | `moveBefore`, `moveAfter`, `duplicate`, `remove`, `copyToComp` | Ordering, timing, parenting, duplication. |
| `AVLayer` | Layer | `source`, switches, track matte, blending, time remap | `replaceSource`, `sourceRectAtTime`, `compPointToSource` | Footage/precomp/solid layers. |
| `ShapeLayer` | AVLayer-like layer | shape contents groups | add shape groups/properties | Procedural vector systems. |
| `TextLayer` | AVLayer-like layer | text document/source text, animators | source text and animator properties | Caption, typography, data-driven text. |
| `CameraLayer` | Layer | camera options, transform | property access | Camera rigs, DOF, look-at systems. |
| `LightLayer` | Layer | light options, transform | property access | Key/rim/fill/point/spot lighting systems. |

## Important parameters
- Timing: `startTime`, `inPoint`, `outPoint` are in seconds.
- Parenting: child transforms are affected by parent transform; preserve world transform when reparenting if needed.
- Track mattes/blending: prefer explicit enums/match behavior; UI state can vary across versions.

## Limitations
- Layer index shifts after inserts/removals.
- Some properties exist only on specific layer types.
- Text and shape internals are deep property trees; adding indexed properties can invalidate references.

## Production example
```jsx
var nullLayer = comp.layers.addNull();
nullLayer.name = "CTRL_Camera";
var cam = comp.layers.addCamera("CAM_Main", [comp.width/2, comp.height/2]);
cam.parent = nullLayer;
```

## Common mistakes
- Referencing layers by fragile index in expressions.
- Applying heavy effects to many individual layers instead of precomps.
- Not preserving transform when parenting generated layers.

## Optimization
Create layers in reverse order when stacking matters, and rename immediately with stable prefixes.

## Related topics
- [Properties, Markers, Masks, Effects](Properties-Markers-Masks-Effects.md)
- [Camera and 3D](../../Camera/camera-and-3d.md)
