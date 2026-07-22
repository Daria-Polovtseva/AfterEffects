# Utility Module Specifications

Status: **Reference / Verified**

## Purpose
Define pure/helper modules that can later be implemented and tested outside as much AE host state as possible.

| Filename | Responsibility | Public functions | Parameters | Returns | Dependencies |
|---|---|---|---|---|---|
| `utils/math.jsx` | Numeric/vector helpers | `clamp`, `lerp`, `mapRange`, `degToRad`, `radToDeg` | numbers/vectors | number/vector | none |
| `utils/time.jsx` | Frame/time conversion | `framesToSeconds`, `secondsToFrames`, `formatTimecode` | frames/time/fps | number/string | none |
| `utils/naming.jsx` | Naming conventions | `slug`, `uniqueName`, `prefix` | string/context | string | project adapter optional |
| `utils/file.jsx` | Path and JSON I/O | `readText`, `writeText`, `readJson`, `ensureFolder` | File/Folder/path | data/status | File/Folder |
| `utils/schema.jsx` | Config validation | `validate`, `requireKeys`, `defaulted` | object/schema | report/object | logger optional |
| `utils/audit.jsx` | Reports | `createReport`, `addFinding`, `toMarkdown` | findings | report/md | logger optional |

## Error handling
Utilities return structured errors for recoverable validation problems and throw only for programmer errors or unrecoverable host failures.

## Related topics
- [Services](../Services/config-logging-localization.md)
- [Core runtime](../Core/runtime.md)
