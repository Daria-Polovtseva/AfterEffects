# Expression Time Functions

Status: **Official / Verified / Reference**

## Purpose
Convert between seconds and frames, create stepped motion, and build frame-accurate procedural animation.

## API reference
| Function / variable | Syntax | Parameters | Output | Usage |
|---|---|---|---|---|
| `time` | `time` | none | current comp time in seconds | Global driver for procedural motion. |
| `framesToTime` | `framesToTime(frames[, fps])` | frame count, optional fps | seconds | Frame offsets and edit delays. |
| `timeToFrames` | `timeToFrames(t[, fps][, isDuration])` | time, fps, duration flag | frame number/count | Frame-accurate triggers. |
| `posterizeTime` | `posterizeTime(fps)` | evaluation fps | no direct value; affects expression sampling | Stop-motion, performance-limited stepping. |

## Examples
```js
// Every 12 frames, toggle opacity
f = timeToFrames(time);
(f % 12) < 6 ? 100 : 0;
```

```js
// 8 fps procedural flicker
posterizeTime(8);
seedRandom(index + Math.floor(timeToFrames(time)/3), true);
random(40, 100);
```

## Common mistakes
- Mixing comp fps and footage fps assumptions.
- Using seconds for editorial frame offsets without conversion.
- Applying `posterizeTime()` to smooth camera motion unintentionally.

## Optimization
Use markers/keyframes for complex timing maps instead of large conditional expression tables.

## Related topics
- [Animation functions](animation-functions.md)
- [Keyframes and interpolation](../Animation/keyframes-and-interpolation.md)
