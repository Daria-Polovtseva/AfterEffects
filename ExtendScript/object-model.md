# ExtendScript Object Model

Status: **Official / Verified / Reference**

## Purpose
Canonical engineering notes for After Effects JSX automation.

## Official links
- Scripting Guide: https://ae-scripting.docsforadobe.dev/
- Scripts in After Effects: https://helpx.adobe.com/after-effects/desktop/automate-in-after-effects/automate-animation/scripts.html

## Object model diagram
```text
app
└── project (Project)
    ├── items[]: CompItem | FootageItem | FolderItem
    │   └── CompItem.layers[]
    │       ├── Layer / AVLayer / CameraLayer / LightLayer / ShapeLayer / TextLayer
    │       └── PropertyGroup -> Property -> keyframes/expression/value
    └── renderQueue -> RenderQueueItem -> OutputModule
```

## Core APIs
| API | Purpose | Important members | Limitations |
|---|---|---|---|
| Application `app` | Global host access | `beginUndoGroup`, `endUndoGroup`, `project`, `settings`, `scheduleTask` | Avoid long blocking UI operations. |
| Project | Project items and state | `items`, `activeItem`, `renderQueue`, `save`, `importFile` | Many operations mutate user project; wrap undo. |
| CompItem | Composition automation | `layers`, `duration`, `frameRate`, `width`, `height`, `workAreaStart` | Layer indices are 1-based and shift on insertion/removal. |
| Layer / AVLayer | Timeline layers | `property`, `source`, `parent`, `trackMatteType`, `timeRemapEnabled` | Some layer types lack AV source; test capabilities. |
| PropertyGroup | Nested property containers | `property(index/name)`, `numProperties`, `addProperty` | Indexed groups can invalidate references after add/remove. |
| Property | Animated values | `setValue`, `setValueAtTime`, `expression`, `numKeys`, interpolation methods | Value dimensionality and type must match property. |
| Marker | Timeline metadata | marker properties and comments | Use consistent schemas for automation. |
| RenderQueue | Batch output | `items`, `render`, templates | Output module templates vary by install. |
| OutputModule | File/output settings | `applyTemplate`, `file` | Codec availability is system-dependent. |
| File / Folder | Filesystem I/O | `open`, `read`, `write`, `exists` | Encoding/path separators need normalization. |
| BridgeTalk | Cross-app messaging | target apps, body, callbacks | Fragile across app versions and blocked hosts. |
| ScriptUI | Panels/dialogs | Window, Panel, controls, layout | CEP/UXP panels are separate technologies. |

## Production usage
- Wrap destructive operations in named undo groups.
- Use dependency injection: pass `app`, logger, config, and adapters instead of reading globals everywhere.
- Use match names for effects/properties wherever available.
- Create controllers first, then generated layers, then expressions, then render settings.

## Example
```jsx
app.beginUndoGroup("Build Controller");
var comp = app.project.activeItem;
var ctrl = comp.layers.addNull();
ctrl.name = "CTRL_Global";
var fx = ctrl.property("ADBE Effect Parade").addProperty("ADBE Slider Control");
fx.name = "Master Glow";
app.endUndoGroup();
```

## Related
- [JSX utilities](../Utilities/jsx-utilities.md)
- [Production architecture](../Architecture/production-architecture.md)
- [Troubleshooting](../Troubleshooting/common-issues.md)
