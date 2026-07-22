# Expression Vector Math

Status: **Official / Verified / Reference**

## Purpose
Provide reusable math patterns for distance, normalization, angle, direction, rotation, parallax, and physics-style expressions.

## API reference and snippets
| Operation | Snippet | Usage |
|---|---|---|
| Distance | `length(a, b)` | Fade by camera distance, proximity triggers. |
| Direction vector | `dir = b - a;` | Aim, offset, force direction. |
| Normalize | `n = normalize(dir);` | Unit direction for motion. |
| Dot product | `dot(a,b)` | Facing tests and angle math. |
| Angle 2D | `radiansToDegrees(Math.atan2(d[1], d[0]))` | Rotation toward target. |
| Perpendicular 2D | `[-n[1], n[0]]` | Ribbon offsets and side vectors. |

## Production examples
```js
// Rotation toward another layer in 2D
p = transform.position;
t = thisComp.layer("CTRL_Target").transform.position;
d = t - p;
radiansToDegrees(Math.atan2(d[1], d[0]));
```

```js
// Spring-like damped overshoot note
// Use keyframe velocity as input, then damp with exp/sin; clamp final amplitude for template safety.
```

## Limitations
Expression math is evaluated per property per frame. Heavy physics simulations should be baked by JSX or represented with keyframes.

## Optimization
Prefer simple vector formulas, avoid deep loops, and centralize expensive calculations on controller properties when possible.

## Related topics
- [Math functions](math-functions.md)
- [Production systems](../Patterns/production-systems.md)
