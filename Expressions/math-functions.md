# Expression Math Functions

Status: **Official / Verified / Reference**

## Purpose
Map controller values, generate deterministic variation, clamp unsafe inputs, and build procedural systems.

## API reference
| Function | Syntax | Parameters | Output | Performance impact | Production pattern |
|---|---|---|---|---|---|
| `linear` | `linear(t, tMin, tMax, value1, value2)` | driver range and output range | scalar/vector | low | Map slider, audio, or distance to opacity/scale/glow. |
| `ease` | `ease(t, tMin, tMax, value1, value2)` | same as linear with smooth interpolation | scalar/vector | low | Soft procedural fades without keyframes. |
| `easeIn` | `easeIn(t, tMin, tMax, value1, value2)` | accelerating interpolation | scalar/vector | low | Delayed starts and anticipation. |
| `easeOut` | `easeOut(t, tMin, tMax, value1, value2)` | decelerating interpolation | scalar/vector | low | Settles, arrivals, fade-outs. |
| `clamp` | `clamp(value, min, max)` | value and bounds | bounded value | low | Protect sliders and prevent invalid ranges. |
| `seedRandom` | `seedRandom(seed, timeless)` | numeric seed, timeless bool | affects following random calls | low | Stable random layouts. |
| `random` | `random(max)` / `random(min,max)` | scalar/vector bounds | random scalar/vector | low-medium | Per-layer offsets, flicker, random colors. |
| `noise` | `noise(value)` | scalar/vector sample coordinate | smooth pseudo-random | medium | Organic drift and wind. |

## Examples
```js
// Distance-based fade with safety clamp
cam = thisComp.activeCamera;
d = length(toWorld(anchorPoint), cam.toWorld([0,0,0]));
clamp(linear(d, 400, 1600, 100, 0), 0, 100);
```

```js
// Stable random delay per layer
seedRandom(index, true);
random(0, .4);
```

## Limitations and mistakes
- `random()` changes over time unless seeded timelessly or used carefully.
- `linear()` extrapolates outside the input range; clamp when needed.
- `noise()` input scale controls frequency; unscaled `time` can be too subtle.

## Optimization
Compute controller references once at the top of an expression and keep random/noise calls minimal on large layer counts.

## Related topics
- [Animation functions](animation-functions.md)
- [Vector math](vector-math.md)
