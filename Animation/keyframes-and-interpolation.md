# Keyframes, Interpolation, and Timing

Status: **Official / Verified / Reference**

## Purpose
Production notes for keyframes, temporal/spatial interpolation, easing, loops, markers, and procedural timing.

## Best practices
- Use markers for beat maps and semantic scene events.
- Use named controller sliders for offsets, duration, overshoot, and delay.
- Prefer reusable easing utilities in JSX and expression presets.
- Convert frame counts with `framesToTime`/`timeToFrames` when frame accuracy matters.

## Related
- [Expressions](../Expressions/reference.md)
- [Reusable systems](../Patterns/reusable-systems.md)
