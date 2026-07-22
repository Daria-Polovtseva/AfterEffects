# AE Automation Framework Architecture

Status: **Reference / Verified**

## Purpose
Design a production JSX automation framework for future professional tools without generating final AE projects yet.

## Official sources
- Adobe Developer After Effects: https://developer.adobe.com/after-effects/
- After Effects scripting guide: https://ae-scripting.docsforadobe.dev/
- Adobe scripts help: https://helpx.adobe.com/after-effects/desktop/automate-in-after-effects/automate-animation/scripts.html

## Compatibility information
The framework must support version checks, feature detection, installed-effect audits, template availability checks, OS path handling, and graceful degradation when plug-ins are unavailable.

## Proposed source layout
```text
src/
  main.jsx
  core/
    appManager.jsx
    projectManager.jsx
    compManager.jsx
    layerManager.jsx
    propertyManager.jsx
    renderManager.jsx
  ui/
    panel.jsx
    controls.jsx
    validators.jsx
  controllers/
    globalController.jsx
    cameraController.jsx
    colorController.jsx
  generators/
    sceneGenerator.jsx
    backgroundGenerator.jsx
    typographyGenerator.jsx
  animationSystems/
    keyframeHelpers.jsx
    proceduralMotion.jsx
    beatSync.jsx
  effects/
    glowSystem.jsx
    colorSystem.jsx
    blurSystem.jsx
  projectBuilders/
    templateBuilder.jsx
    assetBuilder.jsx
  renderTools/
    renderQueueBuilder.jsx
    outputNaming.jsx
  utils/
    math.jsx
    time.jsx
    file.jsx
    logger.jsx
    errors.jsx
    featureDetection.jsx
```

## Design patterns
| Pattern | Role | AE-specific example |
|---|---|---|
| Factory | Create validated objects | `CompFactory.createVerticalReelComp(config)` |
| Builder | Assemble multi-step structures | `SceneBuilder.addControllers().addBackground().addCamera()` |
| Controller | Centralize art direction | Global null with sliders/colors/checkboxes. |
| Manager | Own host-object workflows | `LayerManager`, `RenderManager`, `ProjectManager`. |
| Utility modules | Pure reusable helpers | math/time/path/logging functions. |
| Component architecture | Reusable scene pieces | glow component, particle component, HUD component. |

## Code standards
- One namespace/root object to avoid global pollution.
- No try/catch around imports; load order should be explicit.
- All destructive operations have `validate`, `dryRun`, and `execute` phases.
- User-facing tools emit logs, audit results, and compatibility warnings.
- Use match names for effects and property groups.

## Dependency management
Keep a manifest with minimum AE version, required plug-ins, optional plug-ins, fonts, output templates, source folders, and known fallbacks.

## Error handling and logging
Use typed error categories: validation, missing dependency, unsupported host, path permission, render failure, expression install failure. Log to ScriptUI console area and optional file.

## Example usage
```jsx
AEFramework.main({
  mode: "dryRun",
  scenePreset: "neon_loop",
  requiredPlugins: [],
  optionalPlugins: ["Sapphire", "Trapcode Particular"]
});
```

## Related topics
- [JSX module library](../Libraries/jsx-module-library.md)
- [Core objects](../ExtendScript/objects/README.md)
- [Production architecture](production-architecture.md)
