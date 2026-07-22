# Property, PropertyGroup, Marker, Mask, and Effect

Status: **Official / Verified / Reference**

## Purpose
After Effects animation data is a property tree. Scripts add effects, modify values, create keyframes, set interpolation, install expressions, create masks, and manage markers through `Property` and `PropertyGroup` objects.

## Official sources
- Scripting Guide property section: https://ae-scripting.docsforadobe.dev/
- First-party effect match names: https://ae-scripting.docsforadobe.dev/matchnames/effects/firstparty/

## Compatibility
Use match names for effects and property groups. Some effects/properties are version-, renderer-, or plug-in-dependent.

## API reference
| Object | Role | Properties / methods | Parameters | Usage |
|---|---|---|---|---|
| `PropertyBase` | shared base | `name`, `matchName`, `propertyType`, `parentProperty` | none | Introspection. |
| `PropertyGroup` | nested container | `numProperties`, `property(index/name)`, `addProperty(matchName)` | match name or index | Effects, shapes, text animators. |
| `Property` | animatable value | `value`, `setValue`, `setValueAtTime`, `numKeys`, `keyTime`, interpolation methods, `expression` | value/time/key data | Animation and procedural rigs. |
| Marker property | marker timeline | set marker values/comments/durations | marker object | Beat maps and event metadata. |
| Mask group | vector masks | mask path, feather, opacity, mode | shape/path values | Mattes, reveals, VFX roto. |
| Effect | property group in effect parade | effect parameters | match names and values | Visual processing and controllers. |

## Limitations
- Indexed groups can invalidate stored object references after `addProperty`.
- Values must match property type and dimensions.
- Some parameters are not expression-enabled or not scriptable.

## Production example
```jsx
var effects = layer.property("ADBE Effect Parade");
var slider = effects.addProperty("ADBE Slider Control");
slider.name = "Glow Amount";
slider.property(1).setValue(75);
```

## Common mistakes
- Using localized effect names instead of match names.
- Setting `[x,y]` arrays on scalar properties or vice versa.
- Leaving expressions enabled after a generation error.

## Optimization
Resolve property paths once per operation and write keyframes in ordered time sequence.

## Related topics
- [Built-in effects](../../Effects/built-in-effects.md)
- [Expression reference](../../Expressions/reference.md)
