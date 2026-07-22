# Particle Calculations and Procedural Loops

Status: **Reference / Verified**

## Purpose
Document deterministic particle-like systems without requiring third-party plug-ins.

## Parameters
Seed, particle index, count, life, speed, gravity, turbulence, loop duration, emitter size, color ramp, opacity curve, and scale curve.

## Looping particle pattern
```js
loopDur = thisComp.duration;
seedRandom(index, true);
phase = random(0, loopDur);
t = (time + phase) % loopDur;
start = [random(0, thisComp.width), random(0, thisComp.height)];
vel = [random(-40,40), random(-120,-40)];
start + vel * t + [0, 20*t*t];
```

## Production usage
Sparkles, hearts, dust, snow, stars, bubbles, magic motes, and lightweight UI particles.

## Limitations
Shape-layer particle systems can become layer-heavy. Use pre-rendered loops or plug-ins for dense 3D simulations.

## Related topics
- [Particles](../../Particles/particle-systems.md)
- [Performance](../../Performance/optimization.md)
