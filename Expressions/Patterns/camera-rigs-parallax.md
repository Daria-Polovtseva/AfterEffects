# Camera Rigs and Parallax Systems

Status: **Reference / Verified**

## Purpose
Design camera rigs driven by controller nulls and expression-safe coordinate conversions.

## Rig layers
`CTRL_CameraRig`, `CTRL_CameraAim`, `CAM_Main`, optional `CTRL_DOF`, background depth cards, and 2D label layers.

## Patterns
```js
// Camera orientation
lookAt(transform.position, thisComp.layer("CTRL_CameraAim").toWorld([0,0,0]));
```

```js
// 2.5D parallax offset from depth slider
z = effect("Depth")("Slider");
cam = thisComp.activeCamera;
offset = (cam.transform.position[0] - thisComp.width/2) * z * .001;
value + [offset, 0];
```

## Optimization
Animate rig nulls instead of many layers; precompose background depth groups; avoid per-layer expensive camera sampling in dense scenes.

## Related topics
- [Camera and 3D](../../Camera/camera-and-3d.md)
- [Production systems](../../Patterns/production-systems.md)
