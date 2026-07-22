# 3D Coordinate and Camera Expressions

Status: **Official / Verified / Reference**

## Purpose
Convert points between layer, world, and comp spaces; build camera rigs; orient objects toward targets; and keep scene systems robust under parenting.

## API reference
| Function | Syntax | Parameters | Output | Usage |
|---|---|---|---|---|
| `lookAt` | `lookAt(fromPoint, atPoint)` | two 3D points | orientation value | Auto-orient cameras, lights, and billboards. |
| `toWorld` | `layer.toWorld(point[, t])` | layer-space point, optional time | world point | Parenting-independent position sampling. |
| `fromWorld` | `layer.fromWorld(point[, t])` | world point, optional time | layer-space point | Convert target positions into local coordinates. |
| `toComp` | `layer.toComp(point[, t])` | layer point | comp-space point | Screen-space overlays and labels. |
| `fromComp` | `layer.fromComp(point[, t])` | comp point | layer-space point | Convert UI/screen targets into layer space. |

## Examples
```js
// Camera points to target null
from = transform.position;
target = thisComp.layer("CTRL_Target").toWorld([0,0,0]);
lookAt(from, target);
```

```js
// 2D label follows 3D object
obj = thisComp.layer("GEN_Planet_01");
obj.toComp(obj.anchorPoint);
```

## Limitations and mistakes
- Points must be in compatible coordinate spaces before measuring or orienting.
- 2D layers do not behave like full 3D layers in Z-aware rigs.
- `activeCamera` can be null or not the intended camera in nested comps.

## Optimization
Drive many labels from precomputed/null positions rather than expensive nested conversions on every property.

## Related topics
- [Camera and 3D](../Camera/camera-and-3d.md)
- [Vector math](vector-math.md)
