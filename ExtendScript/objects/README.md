# ExtendScript Core Object Documents

Status: **Official / Verified / Reference**

Purpose: canonical index for After Effects scripting objects. These pages extend the overview in [object model](../object-model.md) and use official Adobe/After Effects scripting sources recorded in [source register](../../References/source-register.md).

| Object | Page | Inheritance / role |
|---|---|---|
| Application | [Application](Application.md) | Global host object `app` |
| Project | [Project](Project.md) | Root project model under `app.project` |
| Item / AVItem / FootageItem / CompItem | [Items and Comps](Items-and-Comps.md) | Project panel objects |
| Layer / AVLayer / ShapeLayer / TextLayer / CameraLayer / LightLayer | [Layers](Layers.md) | Timeline objects inside comps |
| Property / PropertyGroup / Marker / Mask / Effect | [Properties, Markers, Masks, Effects](Properties-Markers-Masks-Effects.md) | Animatable data tree |
| RenderQueue / RenderQueueItem / OutputModule | [Render Queue](Render-Queue.md) | Render automation |
| File / Folder / BridgeTalk / ScriptUI | [Host IO and UI](Host-IO-and-UI.md) | ExtendScript runtime integration |

Compatibility: validate details against the installed After Effects 2026 build and the scripting-guide changelog before shipping tools.
