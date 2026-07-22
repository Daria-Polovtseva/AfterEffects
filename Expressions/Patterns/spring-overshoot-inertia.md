# Spring, Overshoot, and Inertia Systems

Status: **Reference / Verified**

## Purpose
Create responsive motion after keyframes: bounce, overshoot, settle, follow-through, and inertial continuation.

## Parameters
Amplitude, frequency, decay, maximum overshoot, keyframe velocity scale, axis mask, and clamp range.

## Pattern
```js
amp = effect("Overshoot Amp")("Slider");
freq = effect("Overshoot Freq")("Slider");
decay = effect("Overshoot Decay")("Slider");
n = 0;
if (numKeys > 0) {
  n = nearestKey(time).index;
  if (key(n).time > time) n--;
}
if (n > 0) {
  t = time - key(n).time;
  v = velocityAtTime(key(n).time - thisComp.frameDuration/10);
  value + v * amp * Math.sin(freq*t*2*Math.PI) / Math.exp(decay*t);
} else value;
```

## Limitations
Velocity-based expressions can spike near abrupt value changes and can be expensive when applied to many properties.

## Optimization
Clamp output, apply to parent nulls, and bake results for final if the system is static.

## Related topics
- [Animation functions](../animation-functions.md)
- [Vector math](../vector-math.md)
