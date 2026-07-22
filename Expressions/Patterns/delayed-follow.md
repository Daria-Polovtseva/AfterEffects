# Delayed Follow Systems

Status: **Reference / Verified**

## Purpose
Create trails, chains, delayed typography, staggered arrays, and layered parallax by sampling a leader property at earlier times.

## Parameters
Leader layer/property, delay in frames/seconds, falloff per index, maximum delay, smoothing, and fallback value.

## Pattern
```js
leader = thisComp.layer("CTRL_Leader").transform.position;
delayFrames = effect("Delay Frames")("Slider");
offset = index * framesToTime(delayFrames);
leader.valueAtTime(time - offset);
```

## Production usage
Use for ribbon points, duplicated icons, type echoes, and camera follower systems. Expose delay and spacing on a controller null.

## Performance
Medium-high because `valueAtTime()` samples another property. Keep chains short or bake them.

## Related topics
- [Time functions](../time-functions.md)
- [Animation functions](../animation-functions.md)
