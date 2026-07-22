# Composition Architecture

Status: **Official / Verified / Reference**

## Purpose
Define how professional After Effects projects should structure master comps, scene comps, system precomps, mattes, controllers, proxies, and render comps before any JSX generator is implemented.

## Official sources
- Adobe After Effects Help: https://helpx.adobe.com/after-effects/desktop.html
- Render and export basics: https://helpx.adobe.com/after-effects/desktop/render-and-export/basics-of-rendering-and-exporting/basics-rendering-exporting.html
- Essential Properties: https://helpx.adobe.com/after-effects/desktop/motion-graphics/essential-properties/essential-properties.html

## Compatibility information
Comp architecture is stable across AE versions, but renderer-specific features, color-management options, MFR behavior, and Essential Properties vary by host version and template context. Validate in the target AE 2026 build.

## Production hierarchy
```text
MASTER_DELIVERY_1080x1920_30
├── SCN_010_Hook
│   ├── SYS_BG_Procedural
│   ├── SYS_Type_Hook
│   ├── SYS_Particles_Sparkles
│   └── SYS_Glow_Final
├── SCN_020_Payoff
└── ADJ_GlobalGrade
```

## Engineering rules
| Rule | Reason | Automation implication |
|---|---|---|
| Separate master, scene, and system comps | Enables isolated iteration and pre-rendering | Builders should create folders and comp prefixes. |
| Put art-direction controls on named controller layers | Makes generated projects editable | Controller schemas must be documented. |
| Keep final grade near master comp | Prevents inconsistent color across scenes | Render builder should add/check final grade stack. |
| Use system precomps for expensive effects | Improves caching and debugging | Generator should support pre-render/proxy flags. |
| Preserve exact duration/fps contracts | Prevents loop and render mismatches | Config validation must reject mixed fps unless intentional. |

## API reference
Composition automation primarily uses `Project.items.addComp()`, `CompItem.layers`, `LayerCollection` add methods, work-area settings, renderer settings, and nested comp layers.

## Common mistakes
- Building all layers into one giant comp.
- Nesting generated comps without naming or ownership metadata.
- Allowing scene comps to have different fps/durations without a documented reason.
- Applying global color corrections inside each scene instead of a shared final pass.

## Optimization
Pre-render stable systems; use proxies for heavy particle/3D/glow comps; limit adjustment layers that span thousands of pixels unless needed.

## Related topics
- [Layer stack management](layer-stack-management.md)
- [Precomposition strategies](precomposition-strategies.md)
- [Template architecture](../Templates/template-architecture.md)
