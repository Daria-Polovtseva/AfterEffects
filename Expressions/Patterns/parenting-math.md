# Parenting and Coordinate Mathematics

Status: **Reference / Verified**

## Purpose
Keep rigs stable under parenting by converting positions between layer, world, and comp spaces.

## Pattern
```js
// Preserve relation to a moving 3D target while applying local offset
parentLayer = thisComp.layer("CTRL_Rig");
targetWorld = thisComp.layer("Target").toWorld([0,0,0]);
local = parentLayer.fromWorld(targetWorld);
local + [20, -10, 0];
```

## Production usage
Camera targets, HUD labels attached to 3D objects, particle emitters attached to animated nulls, and parent-preserving scripted rebuilds.

## Common mistakes
Mixing comp-space 2D points with world-space 3D points; measuring distance before conversion; assuming `activeCamera` exists in nested comps.

## Related topics
- [3D coordinate functions](../3d-coordinate-functions.md)
- [Camera rigs and parallax](camera-rigs-parallax.md)
