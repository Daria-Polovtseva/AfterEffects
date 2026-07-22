# After Effects 2026 Production Knowledge Base

Status: **Reference / Verified**. This repository is a local encyclopedia for future professional Adobe After Effects scripting, expressions, automation, plug-in research, and complex scene generation. It does **not** contain an After Effects project or copyrighted project files.

## What this repository is
- A production-grade Markdown knowledge base for After Effects 2026 workflows.
- A map of official Adobe, SDK, and plug-in documentation with local engineering notes.
- A reusable architecture guide for JSX scripts, expressions, scene systems, and render pipelines.
- A legal research workspace: only official documentation, official repositories/tutorials, and public legal references are linked or summarized.

## How to search
1. Start with [INDEX](INDEX.md).
2. Use folder names by domain: `Adobe/`, `ExtendScript/`, `Expressions/`, `Effects/`, `Plugins/`, `Scenes/`, `Workflows/`, `Architecture/`, `Patterns/`, `Performance/`, `Troubleshooting/`.
3. Use `rg "topic"` locally for full-text search.

## Canonical rules
- One canonical page per API, expression family, built-in effect family, plug-in, scene pattern, or workflow.
- Pages cross-link to related APIs, expressions, effects, plug-ins, scenes, and workflows.
- Do not copy paid templates, project files, preset packs, cracked software, or copyrighted course material.
- Before future project generation, update this knowledge base from official sources and record new links in `References/source-register.md`.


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

## Engineering foundation
- Core AE scripting objects: [ExtendScript object documents](ExtendScript/objects/README.md)
- Expression engineering system: [Expression engineering index](Expressions/engineering-index.md)
- Automation architecture: [AE Automation Framework](Architecture/AE_Automation_Framework.md)
- JSX module foundation: [JSX module library](Libraries/jsx-module-library.md)
- Production systems: [Production patterns library](Patterns/production-systems.md)
- Quality status: [QUALITY_REPORT](QUALITY_REPORT.md)
