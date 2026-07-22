# Performance Optimization

Status: **Official / Verified / Reference**

## Purpose
Production rules for GPU, CPU, expression, plug-in, memory, render, cache, proxy, and multi-frame rendering optimization.

## Checklist
- Use proxies/pre-renders for heavy simulations, high-radius blur/glow, 3D plug-ins, and nested particle systems.
- Prefer controller-driven expressions; avoid thousands of independent random/time samples.
- Cache layer/property references inside expressions.
- Use posterized expression rates only when the aesthetic allows.
- Test Multi-Frame Rendering compatibility for plug-ins and expressions that touch global state.
- Keep compositions near delivery resolution; use overscan only where effects need edge pixels.
- Centralize color management and bit depth decisions.

## Related
- [Adobe map](../Adobe/after-effects-2026.md)
- [Built-in effects](../Effects/built-in-effects.md)
- [Plug-ins](../Plugins/plugin-catalog.md)
