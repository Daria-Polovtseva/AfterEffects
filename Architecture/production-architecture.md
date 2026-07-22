# Production Architecture

Status: **Reference / Verified**

## Purpose
Reusable architecture for generating professional AE projects later.

## Folder organization
```text
00_ADMIN / 01_ASSETS / 02_PRECOMPS / 03_SCENES / 04_CONTROLLERS / 05_RENDERS / 99_ARCHIVE
```

## Naming conventions
| Type | Pattern | Example |
|---|---|---|
| Controller | `CTRL_<scope>` | `CTRL_Global` |
| Precomp | `PC_<scene>_<role>` | `PC_Neon_BG` |
| Matte | `MATTE_<target>_<purpose>` | `MATTE_Glow_Core` |
| Generated layer | `GEN_<system>_<index>` | `GEN_Stars_024` |

## Controller architecture
- Global null: palette, intensity, seed, fps, master timing.
- Camera null: orbit, dolly, shake, focus distance.
- Lighting null: key/rim/fill intensity and color.
- Scene nulls: per-system controls for particles, ribbons, glows, typography.

## Related
- [ExtendScript object model](../ExtendScript/object-model.md)
- [Templates](../Templates/template-architecture.md)
- [Reusable systems](../Patterns/reusable-systems.md)
