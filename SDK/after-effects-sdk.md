# After Effects C++ SDK

Status: **Official / Verified / Reference**

## Purpose
Local reference for native plug-in development concepts that influence scripting and project architecture.

## Official links
- SDK guide: https://ae-plugins.docsforadobe.dev/
- Adobe Developer After Effects: https://developer.adobe.com/after-effects/
- Official guide repository: https://github.com/docsforadobe/after-effects-plugin-guide

## Important concepts
| Concept | Use | Production note |
|---|---|---|
| Effect plug-ins | Pixel processing and parameter UI | Use when JSX/effects cannot meet realtime or image-processing needs. |
| AEGP suites | Host/project integration | Requires careful version compatibility. |
| AEIO | Import/export pipelines | Relevant for studio asset pipelines. |
| Parameters | Effect controls exposed to AE | Design for keyframing, expressions, presets, and MFR safety. |
| GPU/MFR | Performance architecture | Validate thread safety and render determinism. |

## Limitations
SDK development is C/C++ native work, not JSX. It should be kept separate from script-generation code and treated as compiled dependency research.

## Related
- [Plug-ins](../Plugins/plugin-catalog.md)
- [Performance](../Performance/optimization.md)
