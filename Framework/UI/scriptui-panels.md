# ScriptUI Panel Architecture

Status: **Reference / Verified**

## Purpose
Specify dockable panels, dialogs, progress indicators, validation messages, and non-blocking user feedback for future JSX tools.

## Public components
| Component | Responsibility | Inputs | Outputs |
|---|---|---|---|
| `Panel.create(thisObj, services)` | Build dockable panel/window | AE panel context, services | Window/Panel instance. |
| `Controls.bind(schema)` | Generate UI controls | control schema | bound controls. |
| `Progress.show/update/close` | Long-operation feedback | label, progress, cancel flag | progress state. |
| `MessageList.add` | Audit/log display | severity/message | visible diagnostics. |

## Dockable panel rules
Use the host-provided panel object when available; otherwise create a palette/window for development. Keep UI callbacks thin and route work through runtime operations.

## Safe execution
Every button triggers validation first, then dry run if enabled, then undoable execution. Progress updates should be frequent enough for user trust but not so frequent that they slow layer generation.

## Related topics
- [ScriptUI notes](../../ScriptUI/panels.md)
- [Runtime](../Core/runtime.md)
