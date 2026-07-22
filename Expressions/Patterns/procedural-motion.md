# Procedural Motion Systems

Status: **Reference / Verified**

## Purpose
Build controller-driven motion without hand-keyframing every property.

## Core controls
Frequency, amplitude, phase, seed, delay, loop duration, axis mask, minimum/maximum clamp, and blend amount.

## Expression architecture
```js
ctrl = thisComp.layer("CTRL_Global");
freq = ctrl.effect("Float Frequency")("Slider");
amp = ctrl.effect("Float Amplitude")("Slider");
seedRandom(index + ctrl.effect("Seed")("Slider"), true);
value + [Math.sin(time*freq + random(0, Math.PI*2))*amp, noise(time*freq + index)*amp];
```

## Production usage
Use on parent nulls for groups of layers. Install via JSX from a documented schema so the same controls are available across scenes.

## Performance
Low to medium. Avoid many nested `valueAtTime()` calls; prefer simple sinusoidal/noise functions for large layer counts.

## Related topics
- [Math functions](../math-functions.md)
- [Production systems](../../Patterns/production-systems.md)
