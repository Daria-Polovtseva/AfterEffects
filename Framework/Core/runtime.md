# Core Runtime Specification

Status: **Reference / Verified**

## Purpose
Define safe execution, module loading, undo groups, exception handling, and compatibility guards.

## Public functions
| Function | Parameters | Returns | Responsibility | Errors |
|---|---|---|---|---|
| `Runtime.bootstrap(options)` | config path, mode, logger | runtime context | Load config/services and validate host | Unsupported host, missing config. |
| `Runtime.runUndoable(name, fn)` | undo label, callback | callback result | Wrap `app.beginUndoGroup/endUndoGroup` safely | Rethrows callback errors after closing group. |
| `Runtime.safeExecute(operation)` | operation object with `validate/dryRun/execute` | report | Enforce validation pipeline | Validation or execution report. |
| `Runtime.requireComp(project)` | project | CompItem | Validate active comp | No active comp. |

## Module loading
Use explicit include order from a manifest. Do not hide missing dependencies with try/catch around imports; fail during bootstrap with a clear diagnostic.

## Example usage
```jsx
Runtime.safeExecute({
  validate: function(ctx) { return Validators.projectReady(ctx.project); },
  dryRun: function(ctx) { return Audit.previewSceneBuild(ctx); },
  execute: function(ctx) { return SceneBuilder.build(ctx); }
});
```

## Related topics
- [Framework overview](../Architecture/overview.md)
- [Managers](../Managers/manager-contracts.md)
