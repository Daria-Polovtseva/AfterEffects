# Project Object

Status: **Official / Verified / Reference**

## Purpose
`Project` represents the currently open `.aep` document and owns project items, folders, render queue, selection, file state, and import/save operations.

## Official sources
- Scripting Guide project section: https://ae-scripting.docsforadobe.dev/
- Object model overview: https://ae-scripting.docsforadobe.dev/introduction/objectmodel/

## Compatibility
Project behavior depends on installed AE version, available codecs, permissions, and whether the project has been saved.

## API reference
| Area | Properties / methods | Parameters | Notes |
|---|---|---|---|
| Items | `items`, `item(index)`, `numItems` | 1-based index | Project panel collection. |
| State | `file`, `dirty`, `activeItem`, `selection` | none | Use for audits and active-comp scripts. |
| Create | folder/comp/item collection methods | names, dimensions, fps, duration | Prefer managers that validate names and collisions. |
| Import | `importFile(options)` | `ImportOptions` | Validate paths and footage interpretation after import. |
| Save | `save(file)`, `saveWithDialog()` | File | Never overwrite without explicit policy. |
| Render | `renderQueue` | none | Queue output after project validation. |

## Limitations
- Project item indices change when items are added/removed.
- Active item may be null or a FootageItem, not a CompItem.
- Imported footage interpretation can vary from desired pipeline settings.

## Production example
```jsx
function requireActiveComp(project) {
    if (!(project.activeItem instanceof CompItem)) {
        throw new Error("Select an active composition.");
    }
    return project.activeItem;
}
```

## Common errors
Using active selection as implicit input in production scripts; write explicit validators and user-facing audits.

## Optimization
Cache item lookups by name or ID-like metadata during one operation instead of repeatedly scanning `project.items`.

## Related topics
- [Items and Comps](Items-and-Comps.md)
- [Host IO and UI](Host-IO-and-UI.md)
