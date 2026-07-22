# RenderQueue, RenderQueueItem, and OutputModule

Status: **Official / Verified / Reference**

## Purpose
Render automation queues comps, applies render/output templates, assigns output paths, and starts/polls rendering.

## Official sources
- RenderQueue object: https://ae-scripting.docsforadobe.dev/renderqueue/renderqueue/
- RenderQueueItem object: https://ae-scripting.docsforadobe.dev/renderqueue/renderqueueitem/

## Compatibility
Render and output templates are workstation-specific. Codecs, hardware encoders, and path permissions vary by OS and install.

## API reference
| Object | Role | Key members | Parameters | Usage |
|---|---|---|---|---|
| `RenderQueue` | project render manager | `items`, `render()`, pause/stop controls where available | none | Batch rendering. |
| `RenderQueueItem` | queued comp | `comp`, `status`, `timeSpanStart`, `timeSpanDuration`, `outputModule(index)` | comp/time settings | Per-comp render settings. |
| `OutputModule` | output settings | `file`, `applyTemplate`, settings access where available | template name, file path | Delivery file configuration. |

## Limitations
- Rendering blocks the host and can fail due to missing plug-ins/fonts/codecs.
- Template names are not guaranteed across machines.
- Network paths and permissions need explicit validation.

## Production example
```jsx
var rqItem = app.project.renderQueue.items.add(comp);
rqItem.timeSpanStart = comp.workAreaStart;
rqItem.timeSpanDuration = comp.workAreaDuration;
rqItem.outputModule(1).file = new File("~/Desktop/render.mov");
```

## Common mistakes
- Rendering without a preflight audit.
- Writing over existing files without versioning.
- Assuming output module templates exist.

## Optimization
Pre-render heavy nested comps, use image sequences for fault tolerance, and split long deliverables into renderable sections.

## Related topics
- [Rendering pipeline](../../Rendering/rendering-pipeline.md)
- [Performance](../../Performance/optimization.md)
