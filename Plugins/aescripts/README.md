# aescripts

Status: **Official / Verified / Reference**

## Purpose
aescripts tools including Flow, KBar, Motion Bro, Animation Composer-style workflow references, Newton, RubberHose, Joysticks n Sliders, Duik, Overlord, GeoLayers, BAO Bones. Use each official product page/documentation before scripting.

## Research checklist
- Installation and host compatibility.
- Complete effect list and parameter list from official docs when available.
- GPU/MFR notes, bit depth, color-management behavior, and render determinism.
- Match names and scriptable properties verified on a licensed install, never guessed.
- Which parameters are safe to expose in ScriptUI controllers.
- Expression interaction: drive exposed effect controls, not private UI-only widgets.

## Production workflow
1. Build a built-in fallback first when practical.
2. Encapsulate plug-in layers inside labeled precomps.
3. Expose only art-directable controls on controller nulls.
4. Keep plug-in version notes in project markers or documentation.
5. Pre-render heavy simulations when iteration becomes slow.

## Common mistakes
- Depending on localized effect names.
- Assuming all UI controls are keyframeable or scriptable.
- Combining many high-radius glow/blur/particle passes without proxy and cache strategy.

## Related
- [Plug-in catalog](../plugin-catalog.md)
- [Built-in effects](../../Effects/built-in-effects.md)
- [Performance](../../Performance/optimization.md)
- [Scenes](../../Scenes/scene-library.md)
