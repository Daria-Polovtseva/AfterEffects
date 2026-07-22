# Source Register

Status: **Reference / Verified**

Purpose: track official and legal sources used by this repository. Each downstream page should link back here and to its direct source links.


## Official / legal source links
- Adobe After Effects Help: https://helpx.adobe.com/after-effects/desktop.html
- Adobe expression language reference: https://helpx.adobe.com/after-effects/desktop/work-with-expressions/expression-language-reference/expression-language-reference.html
- Adobe expression basics: https://helpx.adobe.com/after-effects/desktop/work-with-expressions/expression-basics/expression-basics.html
- Adobe scripts in After Effects: https://helpx.adobe.com/after-effects/desktop/automate-in-after-effects/automate-animation/scripts.html
- Adobe Developer After Effects: https://developer.adobe.com/after-effects/
- After Effects Scripting Guide: https://ae-scripting.docsforadobe.dev/
- After Effects Expression Reference: https://ae-expressions.docsforadobe.dev/
- After Effects C++ SDK Guide: https://ae-plugins.docsforadobe.dev/
- First-party effect match names: https://ae-scripting.docsforadobe.dev/matchnames/effects/firstparty/
- AVLayer match names: https://ae-scripting.docsforadobe.dev/matchnames/layer/avlayer/
- Maxon Red Giant user guides: https://help.maxon.net/rg/
- Maxon Cineversity Trapcode training: https://cineversity.maxon.net/en/series/getting-started-with-trapcode
- Boris FX Sapphire AE docs: https://borisfx.com/documentation/sapphire/ae/intro/
- Video Copilot Element 3D Help: https://video-copilot.gitbook.io/element2
- Video Copilot support and tutorials: https://www.videocopilot.net/support
- aescripts Flow product docs: https://aescripts.com/flow/


## Source classification
| Label | Meaning |
|---|---|
| Official | Vendor-owned documentation, SDK docs, product pages, official tutorials, official GitHub repositories. |
| Verified | Public documentation cross-checked against official documentation or current product behavior. |
| Community | Public community notes; use only for troubleshooting context, never as sole authority for APIs. |
| Example | Legal public example, demo, or tutorial analyzed without copying project assets. |
| Reference | Local production synthesis derived from official/legal sources. |

## Research notes added in phase 1 expansion
- The Adobe Developer After Effects page describes automation via menu/command-line scripts and dockable panels; this supports the framework split between core services and UI panels.
- The scripting object model documentation confirms the hierarchy from application to project, compositions, layers, properties, and render queue, which is mirrored in `ExtendScript/objects/`.
- The render queue documentation identifies `RenderQueue`, `RenderQueueItem`, and `OutputModule` as separate automation concerns, which are reflected in the render-manager design.
- The expression reference documentation is used as the canonical source for expression categories and production examples.

## Phase 6-11 official additions
- Adobe color management: https://helpx.adobe.com/after-effects/desktop/adjust-colors/color-management/color-management.html
- Adobe OpenColorIO and ACES: https://helpx.adobe.com/after-effects/desktop/adjust-colors/opencolorio-and-aces-color-management/opencolorio-aces-color-management.html
- Adobe Multi-Frame Rendering: https://helpx.adobe.com/after-effects/desktop/render-and-export/multi-frame-rendering/multi-frame-rendering.html
- AE SDK Multi-Frame Rendering: https://ae-plugins.docsforadobe.dev/effect-details/multi-frame-rendering-in-ae/
- Adobe GPU requirements: https://helpx.adobe.com/after-effects/desktop/get-started/technical-requirements/basics-gpu-after-effects.html
- Adobe render/export basics: https://helpx.adobe.com/after-effects/desktop/render-and-export/basics-of-rendering-and-exporting/basics-rendering-exporting.html
- Adobe Motion Graphics templates: https://helpx.adobe.com/after-effects/desktop/motion-graphics/work-with-motion-graphics-templates/creating-motion-graphics-templates.html
- Adobe Essential Properties: https://helpx.adobe.com/after-effects/desktop/motion-graphics/essential-properties/essential-properties.html
