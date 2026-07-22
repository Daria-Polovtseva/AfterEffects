# Configuration, Logging, Localization, and Compatibility Services

Status: **Reference / Verified**

## Purpose
Define services every future tool must use for predictable behavior across AE versions, languages, workstations, and pipelines.

## Configuration files
| File | Responsibility | Format |
|---|---|---|
| `config/defaults.json` | default dimensions, fps, naming, paths | JSON-compatible data subset. |
| `config/plugins.json` | required/optional effects and fallback map | match-name records from licensed audit. |
| `config/locales/en.json` | UI labels and messages | key/value strings. |
| `config/presets/*.json` | scene/system presets | validated schemas. |

## Public functions
| Function | Parameters | Returns | Notes |
|---|---|---|---|
| `Config.load(file)` | File | object | Validate schema and defaults. |
| `Logger.info/warn/error(message, meta)` | string, object | void | Write UI and optional file log. |
| `I18n.t(key, params)` | key, replacements | string | No hard-coded UI strings in managers. |
| `Compatibility.audit()` | none | report | AE version, OS, GPU setting, installed effects, templates. |

## Error handling
Service errors must include category, message, user action, technical details, and recoverability.

## Related topics
- [Runtime](../Core/runtime.md)
- [Utilities](../Utilities/utility-specs.md)
