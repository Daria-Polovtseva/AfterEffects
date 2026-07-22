# Color Management and Linear Workflow

Status: **Official / Verified / Reference**

## Purpose
Define color-management decisions for future generated projects: working space, linearization, ACES/OCIO, bit depth, blending, footage interpretation, preview consistency, and delivery transforms.

## Official sources
- Color management: https://helpx.adobe.com/after-effects/desktop/adjust-colors/color-management/color-management.html
- OpenColorIO and ACES: https://helpx.adobe.com/after-effects/desktop/adjust-colors/opencolorio-and-aces-color-management/opencolorio-aces-color-management.html

## Compatibility information
After Effects color-management options, OCIO integration, display transforms, and render pipeline behavior are version- and project-setting-dependent. Generated tools should audit project bit depth and color settings rather than silently changing them.

## Engineering decisions
| Decision | Recommendation | Why |
|---|---|---|
| Bit depth | 16-bpc minimum for glow-heavy motion graphics; 32-bpc for HDR/ACES/VFX-style compositing | Reduces banding and clipping. |
| Linear blending | Use intentionally for realistic light/glow blends | Changes opacity, motion blur, and blending appearance. |
| ACES/OCIO | Use for VFX/color-managed pipelines | Requires clear input/output transforms. |
| Social graphics | Keep delivery transform simple and preview on target displays | Avoid mismatched saturation/contrast. |
| Footage interpretation | Audit imported footage | Prevents gamma/color shifts. |

## Common mistakes
- Mixing unmanaged RGB solids with color-managed plates without decisions.
- Using glow values that clip in 8-bpc and then grading aggressively.
- Changing project color settings after look development.

## Optimization
Use 16/32-bpc only where needed; pre-render heavy linear/glow passes if iteration slows. Keep color conversion effects centralized.

## Related topics
- [Glow systems](../Glow/glow-systems.md)
- [Rendering pipeline](../Rendering/rendering-pipeline.md)
