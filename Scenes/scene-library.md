# Scene Library

Status: **Reference / Example**

## Canonical scene guides
| Scene | Built-in implementation | Plug-in implementation | Expressions | Notes |
|---|---|---|---|---|
| Anime edit / AMV | solids, adjustment layers, glow, directional blur, time remap | Sapphire, Twitch-style tools, Flow | loopOut, valueAtTime, wiggle | Use beat markers and short precomps. |
| TikTok/Reels edit | vertical comps, captions, motion blur, speed ramps | Flow, Motion Bro | ease, posterizeTime | Safe-title and mobile contrast. |
| Neon/glow | shape strokes, Glow, Fast Box Blur, Exposure | Sapphire/Deep Glow/Optical Flares | flicker via noise | Use dark background and color controller. |
| Cute/kawaii/pastel | rounded shapes, stars, hearts, soft gradients | Animation Composer libraries | random, loopOut | Limit saturation and use loops. |
| Magic/fantasy | particles, fractal noise, light sweeps, displacement | Particular, Form, Shine | seedRandom, noise, toWorld | Layer core, aura, sparks, haze. |
| Ribbons/light streaks | shape paths, trim paths, directional blur | Tao, 3D Stroke, Sapphire streaks | loopOut, valueAtTime | Precomp for glow and motion blur. |
| Reflection floor/glass/chrome | duplicate/precomp/matte, blur, curves | Element 3D, Sapphire | toWorld for alignment | Requires overscan and careful comp order. |
| VTuber/Y2K/cyberpunk | UI panels, grids, chromatic offsets | Sapphire, Continuum | posterizeTime, random | Build modular overlays. |

## Scene layer order
1. Background texture/precomp.
2. Depth atmosphere/fog.
3. Main subject or typography.
4. Particle/ribbon systems.
5. Lighting/glow passes.
6. Camera adjustment and final grade.

Related: [Workflows](../Workflows/workflow-index.md), [Plug-ins](../Plugins/plugin-catalog.md), [Effects](../Effects/built-in-effects.md).
