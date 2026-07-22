# JSX Module Library Foundation

Status: **Reference / Verified**

## Purpose
Define reusable module APIs for future AE automation tools. This is documentation and template architecture only, not a final user-facing script.

## Core modules
| Module | API design | Inputs | Outputs | Dependencies | Production notes |
|---|---|---|---|---|---|
| Project creation | `ProjectManager.ensureProject()` | app handle, config | project | Application | Do not overwrite unsaved user work. |
| Composition creation | `CompManager.createComp(spec)` | name, size, fps, duration | CompItem | Project | Validate naming collisions. |
| Layer creation | `LayerManager.addSolid/addNull/addText` | comp, layer spec | Layer | CompItem | Rename immediately. |
| Duplication | `LayerManager.duplicate(layer, options)` | source layer | layer copy | Layer | Preserve timing/parent intentionally. |
| Parenting | `Parenting.preserveWorld(child,parent)` | layers | parented layer | Layer transforms | Avoid unexpected jumps. |
| Null controllers | `ControllerFactory.createGlobal(comp)` | comp, schema | controller layer | Effects | Use slider/color/checkbox controls. |
| Marker management | `MarkerManager.setBeatMap(comp, beats)` | comp, marker schema | markers | Property | Store semantic comments. |

## Animation modules
| Module | API design | Inputs | Outputs | Notes |
|---|---|---|---|---|
| Keyframe helpers | `Keyframes.set(prop, times, values, easing)` | property, arrays | keyframes | Validate value dimensions. |
| Easing systems | `Ease.apply(prop, keyIndex, preset)` | property/key/preset | interpolation | Keep presets documented. |
| Loop systems | `Expressions.installLoop(prop,type)` | property/type | expression | Prefer controllers for duration. |
| Procedural animation | `Motion.applyFloat(layer, spec)` | layer/spec | expressions/keyframes | Seed deterministically. |
| Random animation | `Random.applyOffsets(layers, seed)` | layers/seed | offsets | Stable across rebuilds. |
| Spring/overshoot | `Spring.keyframe(prop, spec)` | property/physics settings | keys/expression | Clamp amplitude. |

## Visual modules
| Module | API design | Inputs | Outputs | Plug-in fallback |
|---|---|---|---|---|
| Glow | `GlowSystem.apply(layer, spec)` | layer/intensity/radius/color | effects/precomp | Built-in Glow fallback. |
| Blur | `BlurSystem.apply(layer, spec)` | blur type/radius | effects | Fast Box Blur fallback. |
| Color | `ColorSystem.grade(comp, palette)` | comp/palette | adjustment layers | Curves/Levels/Exposure. |
| Particles | `ParticleSystem.create(comp, spec)` | emitter spec | precomp/layers | Shape-layer fallback. |
| Camera | `CameraSystem.createRig(comp, spec)` | camera settings | camera/nulls | No plug-in required. |
| Lighting | `LightingSystem.create(comp, spec)` | light setup | lights/nulls | Adjustment-layer fallback in 2D. |

## Utility modules
Logging, error handling, time conversion, math helpers, file handling, UI helpers, feature detection, match-name lookup, and audit reporting must be pure or host-adapter-isolated where possible.

## Related topics
- [Automation framework](../Architecture/AE_Automation_Framework.md)
- [Production systems](../Patterns/production-systems.md)
