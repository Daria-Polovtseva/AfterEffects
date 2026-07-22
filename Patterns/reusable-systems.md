# Reusable Production Systems

Status: **Reference / Verified**

| System | Core APIs/effects | Expressions | Plug-in options | Notes |
|---|---|---|---|---|
| Beat reactive animation | markers, sliders, audio amplitude | linear/ease/valueAtTime | Sound Keys | Bake audio data for speed. |
| Auto camera | camera, nulls, parenting | lookAt/toWorld/wiggle | none required | Separate aim and position controls. |
| Particle emitters | shape layers, precomps | seedRandom/random/noise | Particular/Form/Plexus | Provide built-in fallback with shape layers. |
| Floating objects | layers/nulls | noise/sine/valueAtTime | none required | Seed by index for determinism. |
| Background generators | Fractal Noise, Gradient Ramp | loopOut/posterizeTime | Sapphire/Continuum | Pre-render long textures. |
| Glow systems | Glow, Fast Box Blur, Exposure | controller mapping | Sapphire/Deep Glow | Use multi-pass glows and mattes. |
| Depth systems | camera, 3D layers, blur | toWorld/fromWorld | DOF plug-ins | Use depth precomps and proxies. |
| Ribbon generators | shape paths, trim paths | loopOut, vector math | Tao/3D Stroke | Keep paths editable. |
