# Reusable Expression Library

Status: **Reference / Example**

## Wiggle with seed
```js
seedRandom(index, true);
wiggle(effect("Freq")("Slider"), effect("Amp")("Slider"));
```

## Looping offset
```js
loopOut("offset");
```

## Bounce/overshoot note
Use damped sine functions driven by time since nearest keyframe; clamp extreme values for template safety.

## Parallax
```js
cam = thisComp.activeCamera;
z = toWorld(anchorPoint)[2] - cam.toWorld([0,0,0])[2];
value + [z*0.02, z*0.01];
```

Related: [Expression reference](../Expressions/reference.md), [Camera math](../Camera/camera-and-3d.md).
