# File, Folder, BridgeTalk, and ScriptUI

Status: **Official / Verified / Reference**

## Purpose
ExtendScript host services provide filesystem access, cross-application messaging, and classic dockable panels/dialogs.

## Official sources
- Adobe After Effects scripts help: https://helpx.adobe.com/after-effects/desktop/automate-in-after-effects/automate-animation/scripts.html
- Adobe Developer After Effects: https://developer.adobe.com/after-effects/

## API reference
| Object | Role | Key methods/properties | Parameters | Usage |
|---|---|---|---|---|
| `File` | file path and I/O | `exists`, `open`, `read`, `write`, `close`, `copy`, `remove` | mode, encoding, path | Config, logs, imports, manifests. |
| `Folder` | directory path | `exists`, `create`, `getFiles` | path/filter | Asset discovery and output folders. |
| `BridgeTalk` | cross-app messaging | target, body, callbacks, send | app target, code string | Photoshop/Illustrator pipeline hooks. |
| `ScriptUI` | UI toolkit | `Window`, panels, controls, layout | control type, bounds/text | Dockable panels and dialogs. |

## Limitations
- File encodings and platform path separators need normalization.
- BridgeTalk depends on installed/running Adobe apps and security context.
- ScriptUI is not UXP; modern web-panel patterns do not directly apply.

## Production example
```jsx
var logFile = new File(Folder.userData.fsName + "/ae-tool.log");
logFile.open("a");
logFile.writeln(new Date().toISOString() + " build started");
logFile.close();
```

## Common mistakes
- Writing logs into project folders without permission checks.
- Using blocking file scans on large asset trees from a UI click.
- Mixing ScriptUI and CEP/UXP assumptions.

## Optimization
Cache config files, use narrow file filters, and keep UI handlers short.

## Related topics
- [ScriptUI panels](../../ScriptUI/panels.md)
- [JSX module library](../../Libraries/jsx-module-library.md)
