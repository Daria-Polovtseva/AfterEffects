# After Effects Expression Reference

Status: **Official / Verified / Reference**

## Purpose
Canonical expression knowledge base for reusable animation systems.

## Official links
- Adobe expression language reference: https://helpx.adobe.com/after-effects/desktop/work-with-expressions/expression-language-reference/expression-language-reference.html
- Adobe expression basics: https://helpx.adobe.com/after-effects/desktop/work-with-expressions/expression-basics/expression-basics.html
- Community-hosted expression reference: https://ae-expressions.docsforadobe.dev/

## Important functions
| Function | Syntax | Parameters | Production usage | Mistakes / optimization |
|---|---|---|---|---|
| `wiggle` | `wiggle(freq, amp, octaves, amp_mult, t)` | frequency, amplitude, optional detail/time | Organic camera shake, glow flicker, floating objects | Avoid on hundreds of properties; seed and posterize when acceptable. |
| `loopIn` / `loopOut` | `loopOut(type, numKeyframes)` | `cycle`, `pingpong`, `offset`, `continue` | Looped TikTok/AMV/reel animation | Needs keyframes; precomp exact loop duration. |
| `valueAtTime` | `prop.valueAtTime(t)` | sampled time | Delays, trails, follow-through | Expensive if nested deeply; cache layer refs in variables. |
| `velocity` | `velocity` or `prop.velocityAtTime(t)` | current/sample time | Dynamic squash, motion-based blur/glow | Noisy near discontinuities. |
| `linear` | `linear(t,tMin,tMax,v1,v2)` | remap range | Controller mapping | Clamp if overshoot is undesirable. |
| `ease/easeIn/easeOut` | `ease(t,tMin,tMax,v1,v2)` | eased remap | Procedural animation without keys | Do not expect graph-editor bezier precision. |
| `clamp` | `clamp(value,min,max)` | bounds | Protect user controls | Clamp before expensive downstream math. |
| `seedRandom/random` | `seedRandom(seed,timeless); random(a,b)` | seed, timeless, ranges | Deterministic particles and offsets | Use index/name seeds for stable templates. |
| `noise` | `noise(value)` | scalar/vector input | Smooth procedural drift | Scale time/input deliberately. |
| `posterizeTime` | `posterizeTime(fps)` | sampled fps | Stepped animation, performance cap | Applies to expression evaluation style. |
| `framesToTime/timeToFrames` | `framesToTime(frames,fps)` | frames/fps | Frame-accurate rigs | Beware comp vs footage fps. |
| `lookAt` | `lookAt(from, at)` | 3D points | Auto-orient cameras/lights | Coordinate spaces must match. |
| `toWorld/fromWorld` | `layer.toWorld(point)` | layer-space point | Parenting-independent spatial rigs | Use 3D layers for Z-aware systems. |

## Vector/camera math patterns
```js
// Delayed follower
leader = thisComp.layer("Leader").transform.position;
delay = effect("Delay Frames")("Slider") * thisComp.frameDuration;
leader.valueAtTime(time - delay);
```

```js
// Deterministic floating object
seedRandom(index, true);
base = value;
base + [noise(time*.35 + random(100))*40, Math.sin(time*2 + random(6))*20];
```

## Related
- [Reusable expressions](../Patterns/reusable-expressions.md)
- [Camera and 3D](../Camera/camera-and-3d.md)
- [Optimization](../Performance/optimization.md)
