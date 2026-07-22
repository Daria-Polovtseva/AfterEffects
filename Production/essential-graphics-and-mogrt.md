# Essential Graphics and Motion Graphics Templates

Status: **Official / Verified / Reference**

## Purpose
Document the professional workflow for exposing editable controls, Essential Properties, and Motion Graphics Templates (`.mogrt`) without creating templates yet.

## Official sources
- Creating Motion Graphics templates: https://helpx.adobe.com/after-effects/desktop/motion-graphics/work-with-motion-graphics-templates/creating-motion-graphics-templates.html
- Essential Properties: https://helpx.adobe.com/after-effects/desktop/motion-graphics/essential-properties/essential-properties.html

## Compatibility information
Essential Graphics workflows depend on After Effects/Premiere Pro versions, supported exposed properties, fonts, media replacement support, and installed effects. Validate every exposed control in the consuming application.

## Control exposure model
| Control type | Recommended use | Notes |
|---|---|---|
| Slider | intensity, speed, delay, count, thresholds | Clamp downstream expressions. |
| Color | palette tokens, glow colors, UI colors | Use controller-driven color system. |
| Checkbox | optional systems and render variants | Hide/disable via opacity or effect enablement. |
| Dropdown/menu where supported | style variants | Provide stable option labels. |
| Source text | titles, captions, labels | Font fallback and text box overflow must be tested. |
| Media replacement | logo/photo/video slots | Validate aspect ratio and alpha assumptions. |

## Production usage
Expose the minimum art-directable surface. Keep technical controls hidden in internal controller layers. Name controls for editors, not engineers.

## Common mistakes
- Exposing too many low-level plug-in parameters.
- Depending on fonts/effects not installed by the editor.
- Forgetting mobile/title-safe readability for social templates.

## Optimization
Precompute heavy visual systems and expose only blend/intensity/timing controls to Essential Graphics.

## Related topics
- [Template architecture](../Templates/template-architecture.md)
- [Manager contracts](../Framework/Managers/manager-contracts.md)
