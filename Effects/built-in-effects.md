# Built-in Effects Catalog

Status: **Official / Verified / Reference**

## Official links
- Adobe effect list: https://helpx.adobe.com/after-effects/desktop/apply-effects-and-animation-presets/effects-and-animation-presets/effect-list.html
- First-party effect match names: https://ae-scripting.docsforadobe.dev/matchnames/effects/firstparty/

## Production effect table
| Effect | Match name note | Purpose | Key parameters | Optimization / limitations | Alternatives |
|---|---|---|---|---|---|
| Glow | use first-party match-name table | Bloom highlights | threshold, radius, intensity, colors | Preblur/matte to reduce cost; watch 8/16/32-bpc behavior | Sapphire Glow, Deep Glow-style layered glows |
| Fast Box Blur | official match name table | Cheap blur | radius, iterations, repeat edge | Great for mattes; large radii can still cost | Gaussian Blur, Camera Lens Blur |
| Gaussian Blur | official match name table | Softening | blurriness, dimensions | Simple but less controllable than box iterations | Fast Box Blur |
| CC Light Sweep | official match name table | Moving specular sweep | center, direction, width, intensity | Animate on precomp; can band in 8-bpc | Sapphire/Continuum light effects |
| Directional Blur | official match name table | Linear streak blur | direction, blur length | Use on precomped streak layers | Transform motion blur, CC Force Motion Blur |
| Levels / Curves / Exposure | official match name table | Color and contrast | black/white/gamma, curves, exposure | Prefer adjustment layers and 32-bpc where needed | Lumetri Color |
| Tint / Fill / Gradient Ramp | official match name table | Palette control | colors, blend amount, ramp points | Centralize colors with controller null | Shape fills, solids |
| Turbulent Displace / Fractal Noise / Noise | official match name table | Procedural texture/displacement | amount, size, evolution, contrast | Pre-render reusable textures for heavy scenes | Sapphire textures, Trapcode Form fields |
| Displacement Map | official match name table | Map-driven distortion | map layer/channel, max displacement | Precomp map at comp size; avoid huge maps | Turbulent Displace |
| Optics Compensation | official match name table | Lens warp | FOV, reverse | Edge pixels need overscan | Sapphire LensDistort |
| Motion Tile / Transform | official match name table | Repetition and transform stack | tile width/height, mirror, scale, skew | Use to preserve native transform stack | Repeater, precomp tiling |
| Sharpen | official match name table | Detail accent | amount | Easy to overdo; apply late | Unsharp Mask |
| Lumetri Color | official match name table | Broad color pipeline | basic, creative, curves | Heavy in some stacks; centralize grading | Curves/Levels/Exposure |

## Common mistakes
- Applying heavy effects separately on many layers instead of precomping.
- Scripting by display names; use match names when adding effects.
- Forgetting built-in alternatives for plug-in-dependent looks.

## Related
- [Glow systems](../Glow/glow-systems.md)
- [Rendering](../Rendering/rendering-pipeline.md)
- [Plug-in catalog](../Plugins/plugin-catalog.md)
