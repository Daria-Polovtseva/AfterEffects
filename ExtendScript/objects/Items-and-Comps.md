# Item, AVItem, FootageItem, and CompItem

Status: **Official / Verified / Reference**

## Purpose
Project-panel objects define source media and compositions. `Item` is the common base; `AVItem` represents audiovisual sources; `FootageItem` wraps imported/solid/placeholder footage; `CompItem` is the timeline container for layers.

## Official sources
- Scripting Guide: https://ae-scripting.docsforadobe.dev/
- Object model overview: https://ae-scripting.docsforadobe.dev/introduction/objectmodel/

## Compatibility
Newer AE versions may expose additional comp/layer capabilities. Validate feature availability before using 2026-specific methods in shared tools.

## API reference
| Object | Inheritance | Key properties | Key methods | Production usage |
|---|---|---|---|---|
| `Item` | base | `name`, `parentFolder`, `id` where available, `comment` | `remove()` | Folder organization and metadata. |
| `AVItem` | Item | `width`, `height`, `duration`, `frameRate`, `pixelAspect` | source-level operations | Source validation and render-size checks. |
| `FootageItem` | AVItem | `mainSource`, interpretation values | `replace()`, proxy methods where available | Asset relink/proxy/placeholder workflows. |
| `CompItem` | AVItem | `layers`, `duration`, `frameRate`, `workAreaStart`, `workAreaDuration`, `renderer` | layer add/duplicate/precompose APIs through `layers` | Scene generation and template assembly. |

## Parameters and methods
- Composition creation typically requires name, width, height, pixel aspect, duration, and frame rate.
- Layer creation from `CompItem.layers` requires layer source/type plus insertion and timing decisions.
- Precompose workflows require selected layer indices, new comp name, and move-attributes policy.

## Limitations
- Layer collections are 1-based.
- Precompose and layer insertion alter indices; collect stable references carefully.
- Comp renderer capabilities affect 3D, cameras, lights, and material options.

## Production example
```jsx
var comp = app.project.items.addComp("PC_Neon_Main", 1920, 1080, 1, 8, 30);
comp.workAreaStart = 0;
comp.workAreaDuration = 8;
```

## Common mistakes
- Creating comps without pipeline naming prefixes.
- Assuming footage duration/fps matches comp settings.
- Leaving generated comps in root instead of managed folders.

## Optimization
Build project folder maps once, then route assets/precomps/renders predictably.

## Related topics
- [Layers](Layers.md)
- [Project](Project.md)
- [Template architecture](../../Templates/template-architecture.md)
