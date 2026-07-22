# ScriptUI Panels and Tools

Status: **Official / Verified / Reference**

## Purpose
Guide for dockable JSX panels, modal dialogs, controls, progress UI, validation, and error reporting.

## Best practices
- Keep UI code thin; route actions into testable service modules.
- Provide dry-run/audit mode before destructive project edits.
- Use progress text and cancel flags for long layer-generation loops.
- Store preferences in a documented schema and validate on load.
- Never wrap imports in try/catch; load dependencies predictably and fail loudly.

## Common controls
Buttons trigger commands, dropdowns select scene presets, sliders expose numeric ranges, checkboxes enable optional systems, edit text fields provide naming/prefix settings, and list boxes show audit results.

## Related
- [ExtendScript object model](../ExtendScript/object-model.md)
- [Utilities](../Utilities/jsx-utilities.md)
