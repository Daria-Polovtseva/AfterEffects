# Application Object

Status: **Official / Verified / Reference**

## Purpose
`app` is the top-level After Effects scripting host object. Production scripts use it to access the current project, group undo operations, schedule host tasks, inspect version/build details, open/save projects, and coordinate render automation.

## Official sources
- Adobe Developer After Effects: https://developer.adobe.com/after-effects/
- After Effects Scripting Guide: https://ae-scripting.docsforadobe.dev/
- Scripting guide changelog: https://ae-scripting.docsforadobe.dev/introduction/changelog/

## Compatibility information
Use feature detection for properties or methods added in newer AE releases. Do not hard-code behavior from old CS6-era examples without checking the current 2026 host.

## API reference
| Area | Properties / methods | Parameters | Production usage |
|---|---|---|---|
| Project access | `app.project` | none | Entry point for project items, comps, layers, and render queue. |
| Undo | `beginUndoGroup(name)`, `endUndoGroup()` | descriptive group name | Wrap every destructive multi-step operation. |
| Versioning | `version`, `buildName`, `buildNumber` where available | none | Gate features and write compatibility warnings. |
| Scheduling | `scheduleTask(code, delay, repeat)`, `cancelTask(id)` | code string, ms delay, repeat flag | Defer UI-safe work or progress updates; avoid background-like assumptions. |
| Commands | `executeCommand(commandID)`, command lookup helpers where available | numeric command ID | Use sparingly; command IDs can be brittle and UI-state dependent. |

## Limitations
- AE scripting runs in the host process; long loops block UI.
- Some app state is user-specific: templates, preferences, installed effects, fonts, GPU settings.
- Command execution is less stable than object-model APIs.

## Production example
```jsx
app.beginUndoGroup("Build Scene Controllers");
try {
    var project = app.project || app.newProject();
    // create folders, comps, controller nulls, markers
} finally {
    app.endUndoGroup();
}
```

## Common errors
- Forgetting `endUndoGroup()` after exceptions.
- Mutating the active project without an audit or dry-run mode.
- Assuming render templates or effects exist on every workstation.

## Optimization
Batch layer/property edits inside one undo group; reduce UI refresh by creating structure first, then applying expressions/effects.

## Related topics
- [Project](Project.md)
- [Render Queue](Render-Queue.md)
- [AE automation framework](../../Architecture/AE_Automation_Framework.md)
