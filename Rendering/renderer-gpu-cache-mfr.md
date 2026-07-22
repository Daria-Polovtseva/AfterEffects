# Renderers, GPU Acceleration, Cache Systems, and Multi-Frame Rendering

Status: **Official / Verified / Reference**

## Purpose
Document render-engine decisions that affect future automation: renderer selection, GPU acceleration, MFR, RAM/disk cache, proxies, and render queue safety.

## Official sources
- GPU and GPU driver requirements for After Effects: https://helpx.adobe.com/after-effects/desktop/get-started/technical-requirements/basics-gpu-after-effects.html
- Multi-Frame Rendering: https://helpx.adobe.com/after-effects/desktop/render-and-export/multi-frame-rendering/multi-frame-rendering.html
- Multi-Frame Rendering in AE SDK: https://ae-plugins.docsforadobe.dev/effect-details/multi-frame-rendering-in-ae/
- Render and export basics: https://helpx.adobe.com/after-effects/desktop/render-and-export/basics-of-rendering-and-exporting/basics-rendering-exporting.html

## Renderer differences
| Renderer / feature | Use | Limitations |
|---|---|---|
| Classic 3D | Standard layer/camera/light compositing | No true extruded geometry; fast and predictable. |
| Cinema 4D renderer | Extruded text/shape workflows | Different material/render behavior; may be slower. |
| Advanced 3D / renderer-specific features | Modern 3D workflows where available | Validate feature availability and plug-in compatibility. |
| Mercury GPU Acceleration | GPU-supported effects and faster previews/renders | GPU support depends on OS, driver, and hardware. |

## Multi-Frame Rendering
MFR renders multiple frames concurrently when the project, effects, expressions, and plug-ins are compatible. Third-party native effects must be designed for thread-safe rendering to benefit reliably.

## Cache systems
| Cache | Purpose | Automation note |
|---|---|---|
| RAM preview cache | interactive preview | Heavy expressions/effects reduce reuse. |
| Disk cache | persistent cached frames | User preference/location dependent. |
| Proxies | low-cost source replacement | Generator should document proxy paths and invalidation. |
| Pre-renders | stable expensive systems | Prefer image sequences for fault tolerance. |

## Common mistakes
- Assuming GPU acceleration speeds every effect.
- Treating MFR as a fix for non-thread-safe plug-ins or expressions with global side effects.
- Filling disk cache with oversized overscan precomps.
- Rendering directly to delivery codec for unstable long jobs instead of image sequences.

## Related topics
- [Performance optimization](../Performance/optimization.md)
- [Render Queue API](../ExtendScript/objects/Render-Queue.md)
