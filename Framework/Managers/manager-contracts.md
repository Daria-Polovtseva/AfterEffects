# Manager Contracts

Status: **Reference / Verified**

## Purpose
Define implementation-ready module specs for project, comp, layer, property, effect, controller, and render managers.

| Filename | Responsibility | Public functions | Parameters | Return values | Dependencies | Error handling |
|---|---|---|---|---|---|---|
| `core/projectManager.jsx` | Project folders/items/imports | `ensureFolders`, `findItem`, `importAsset`, `saveVersioned` | project, specs, paths | item/folder/report | File, Folder, Project | Missing path, duplicate name. |
| `core/compManager.jsx` | Comp creation/settings | `createComp`, `ensureComp`, `setWorkArea` | comp spec | CompItem | Project | Invalid fps/duration/size. |
| `core/layerManager.jsx` | Layer creation/order/timing | `addNull`, `addSolid`, `addText`, `moveToZone`, `setTiming` | comp, layer spec | Layer | CompItem | Unsupported layer type. |
| `core/propertyManager.jsx` | Property reads/writes/keyframes | `resolvePath`, `setValue`, `setKeys`, `installExpression` | layer/property spec | Property/report | PropertyGroup | Type mismatch/expression error. |
| `effects/effectManager.jsx` | Effects by match name | `addEffect`, `setParam`, `auditEffect` | layer, match name, params | Effect/report | PropertyGroup | Missing effect or parameter. |
| `controllers/controllerManager.jsx` | Controller nulls/schemas | `createController`, `addSlider`, `addColor`, `bindExpression` | schema | controller layer | Layer/effects | Duplicate control names. |
| `render/renderManager.jsx` | Render queue/output | `queueComp`, `applyTemplates`, `setOutput`, `preflight` | comp/render spec | RenderQueueItem/report | RenderQueue | Missing template/path denied. |

## Example usage
```jsx
var comp = CompManager.ensureComp(project, spec.masterComp);
var ctrl = ControllerManager.createController(comp, schema.globalControls);
LayerManager.moveToZone(ctrl, "CONTROLLERS");
```

## Related topics
- [JSX module library](../../Libraries/jsx-module-library.md)
- [Render queue API](../../ExtendScript/objects/Render-Queue.md)
