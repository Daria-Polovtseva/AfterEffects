# Adobe After Effects 2026 Documentation Map

Status: **Official / Verified / Reference**

## Purpose
Central map for After Effects 2026 scripting, expressions, automation, composition design, rendering, color, performance, and scene generation.

## Official links
- Adobe Help: https://helpx.adobe.com/after-effects/desktop.html
- Scripts in After Effects: https://helpx.adobe.com/after-effects/desktop/automate-in-after-effects/automate-animation/scripts.html
- Adobe Developer After Effects: https://developer.adobe.com/after-effects/
- Scripting Guide: https://ae-scripting.docsforadobe.dev/
- Expression Reference: https://ae-expressions.docsforadobe.dev/
- SDK Guide: https://ae-plugins.docsforadobe.dev/

## Production domains
| Domain | Local page | Notes |
|---|---|---|
| Project and comps | [ExtendScript object model](../ExtendScript/object-model.md) | Use app/project/item/comp/layer/property hierarchy. |
| Expressions | [Expression reference](../Expressions/reference.md) | JavaScript expression engine differs from ExtendScript automation. |
| Effects | [Built-in effects](../Effects/built-in-effects.md) | Prefer match names for script reliability. |
| Render | [Rendering pipeline](../Rendering/rendering-pipeline.md) | Separate preview, delivery, archive, and proxy settings. |
| Color/performance | [Optimization](../Performance/optimization.md) | Validate bit depth, linearization, GPU support, MFR compatibility. |

## Common mistakes
- Confusing expression JavaScript with ExtendScript JSX.
- Using localized display names instead of match names.
- Baking scene logic into individual layers instead of controller nulls/effect controls.
- Building plug-in-dependent systems without built-in fallbacks.
