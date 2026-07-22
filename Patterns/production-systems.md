# Production Patterns Library

Status: **Reference / Verified**

## Purpose
Reusable high-level systems for future procedural scene generation and professional JSX tools.

| System | Layer architecture | Controllers | Expressions | Plug-ins | No-plug-in implementation | Performance / automation notes |
|---|---|---|---|---|---|---|
| Beat Reactive | audio/null markers, controller null, target layers | beat intensity, decay, delay | `linear`, `ease`, `valueAtTime` | Sound Keys optional | Convert audio to keyframes/markers and drive sliders | Bake audio analysis before final render. |
| Audio Visualization | bars/rings/particles precomp | frequency bands, gain, smoothing | `linear`, `clamp` | Trapcode/Sapphire optional | Shape repeaters and scale expressions | Limit layer count or pre-render. |
| Camera Shake | camera parent null | amp, freq, seed | `wiggle`, `seedRandom` | none | Parent camera to null and apply wiggle | Shake parent instead of every layer. |
| Procedural Camera | camera + aim null + path nulls | orbit, dolly, focus, roll | `lookAt`, `toWorld`, `ease` | none | Null hierarchy and keyframes | Keep DOF controllable. |
| Particle Generator | emitter null, particle precomp, render precomp | count, speed, life, seed | `random`, `noise`, `valueAtTime` | Particular/Form/Plexus | Shape layers/repeaters/precomps | Pre-render dense systems. |
| Glow Controller | source precomp, glow passes, grade layer | threshold, radius, intensity, color | controller mapping | Sapphire/Deep Glow | Multi-pass built-in Glow/Fast Box Blur | Avoid clipping; use 16/32-bpc when needed. |
| Neon System | strokes, core, haze, reflection | flicker, pulse, palette | `noise`, `wiggle`, `loopOut` | Optical Flares/Sapphire optional | Shape strokes + Glow + reflections | Precomp glows for reuse. |
| Magic Effect | core aura, particles, displacement, light sweep | energy, spawn, turbulence | `seedRandom`, `noise`, `toWorld` | Particular/Shine/Form | Fractal Noise + shape particles | Separate aura, sparks, haze. |
| Anime Edit | clip precomps, transitions, impact frames, typography | beat, shake, flash, speed | `loopOut`, `valueAtTime` | Sapphire/Flow optional | Built-in blur/glow/time remap | Organize by beat sections. |
| TikTok Edit | vertical master, caption precomps, loops | safe margins, hook timing | `ease`, `posterizeTime` | Motion Bro/Flow optional | Text animators + shape transitions | Verify mobile readability. |
| AMV Workflow | music map, scene bins, transition comps | beat groups, intensity | `valueAtTime`, `velocity` | Sapphire/Trapcode optional | Built-in effects and time remap | Use markers as source of truth. |
| Typography | text layers, animators, controllers | range, delay, style | `linear`, `ease`, `timeToFrames` | none required | Text animators + selectors | Font audit required. |
| HUD Interface | shape modules, grids, labels, data nulls | palette, scanline, flicker | `posterizeTime`, `random` | Sapphire/Continuum optional | Shape layers and expressions | Build modular components. |

## Automation possibilities
Each system should expose a JSON-like schema, validate required assets/effects, create controller layers, generate layers/precomps, install expressions, and produce an audit report.

## Related topics
- [JSX module library](../Libraries/jsx-module-library.md)
- [Scenes](../Scenes/scene-library.md)
- [Expressions](../Expressions/engineering-index.md)
