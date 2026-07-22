# Expression Animation Functions

Status: **Official / Verified / Reference**

## Purpose
Build reusable motion behavior: shake, loops, delayed followers, velocity-reactive effects, and procedural animation.

## API reference
| Function | Syntax | Parameters | Output | Performance impact | Production pattern |
|---|---|---|---|---|---|
| `wiggle` | `wiggle(freq, amp[, octaves=1][, amp_mult=.5][, t=time])` | frequency, amplitude, detail, decay, sample time | property-shaped value | medium | Camera shake, hand-held motion, flicker. |
| `loopIn` | `loopIn(type, numKeyframes)` | loop type, keyframe count | property value | low | Repeating intro motion before keys. |
| `loopOut` | `loopOut(type, numKeyframes)` | `cycle`, `pingpong`, `offset`, `continue` | property value | low | Seamless loops and reels. |
| `valueAtTime` | `property.valueAtTime(t)` | sample time | sampled value | medium-high | Delays, trails, follow-through. |
| `velocity` | `velocity` / `velocityAtTime(t)` | optional sample time | derivative vector/scalar | medium | Motion-reactive blur, glow, squash. |

## Examples
```js
// Controller-limited wiggle
freq = effect("Shake Freq")("Slider");
amp = effect("Shake Amp")("Slider");
wiggle(freq, amp);
```

```js
// Delayed follower in frames
leader = thisComp.layer("CTRL_Leader").transform.position;
frames = effect("Delay Frames")("Slider");
leader.valueAtTime(time - framesToTime(frames));
```

## Limitations and mistakes
- `valueAtTime()` chains can become expensive when many layers sample other expensive expressions.
- `wiggle()` on hundreds of properties can slow previews; drive fewer parent nulls where possible.
- Loop functions require meaningful keyframes.

## Optimization
Use parent-level procedural motion, bake or pre-render stable systems, and apply `posterizeTime()` only when stepped evaluation is aesthetically acceptable.

## Related topics
- [Time functions](time-functions.md)
- [Reusable production systems](../Patterns/production-systems.md)
