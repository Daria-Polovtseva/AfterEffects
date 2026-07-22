# Framework Architecture Overview

Status: **Reference / Verified**

## Purpose
Pre-implementation specification for the future AE automation framework. This folder converts architecture concepts into implementable module contracts without creating final scripts.

## Layers
| Layer | Responsibility |
|---|---|
| Entry | `main.jsx` bootstraps namespace, config, services, and selected operation. |
| Core | Host adapters for app/project/comp/layer/property/render APIs. |
| Managers | Stateful orchestration for projects, comps, layers, effects, render queue, assets. |
| Services | Logging, config, localization, compatibility, plugin audit, validation. |
| UI | ScriptUI/dockable panel contracts, progress, messages, settings forms. |
| Utilities | Pure math/time/path/string/schema helpers. |

## Plugin architecture
Plug-ins are optional capability providers. The framework records installed match names from a licensed host audit, maps high-level capabilities to plug-in or built-in fallbacks, and never guesses hidden/private parameters.

## Related topics
- [Core runtime](../Core/runtime.md)
- [Services](../Services/config-logging-localization.md)
- [UI panels](../UI/scriptui-panels.md)
