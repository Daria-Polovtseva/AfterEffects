# Expression Engineering Index

Status: **Official / Verified / Reference**

Purpose: split expression knowledge into canonical engineering pages with syntax, parameters, production patterns, reusable snippets, and optimization notes.

Official sources:
- Adobe expression language reference: https://helpx.adobe.com/after-effects/desktop/work-with-expressions/expression-language-reference/expression-language-reference.html
- Adobe expression basics: https://helpx.adobe.com/after-effects/desktop/work-with-expressions/expression-basics/expression-basics.html
- Expression reference mirror/source project: https://ae-expressions.docsforadobe.dev/

Compatibility: After Effects expression behavior depends on the selected expression engine, property dimensionality, layer type, and comp timing. Validate performance inside AE 2026 before deploying templates.

| Category | Page | Includes |
|---|---|---|
| Math | [Math functions](math-functions.md) | `linear`, `ease`, `easeIn`, `easeOut`, `clamp`, `random`, `seedRandom`, `noise` |
| Animation | [Animation functions](animation-functions.md) | `wiggle`, `loopIn`, `loopOut`, `valueAtTime`, `velocity` |
| Time | [Time functions](time-functions.md) | `time`, `framesToTime`, `timeToFrames`, `posterizeTime` |
| 3D coordinates | [3D coordinate functions](3d-coordinate-functions.md) | `lookAt`, `toWorld`, `fromWorld`, `toComp`, `fromComp` |
| Vector math | [Vector math](vector-math.md) | normalization, distance, angles, rotations |

Related: [Reusable expressions](../Patterns/reusable-expressions.md), [Performance](../Performance/optimization.md).
