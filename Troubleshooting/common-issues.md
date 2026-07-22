# Troubleshooting

Status: **Reference / Verified**

| Issue | Likely cause | Fix |
|---|---|---|
| Script cannot find effect | Localized display name or missing plug-in | Use match names and verify installation. |
| Expression disabled | Error, wrong dimensionality, missing layer/control | Add defensive controls and naming validation. |
| Render crash | Memory pressure, plug-in bug, GPU driver, codec | Pre-render, reduce concurrency, update plug-in/driver, change codec. |
| UI panel fails | ScriptUI/CEP path or version mismatch | Isolate host technology and log startup. |
| Slow timeline | Heavy expressions/effects at layer level | Precomp, bake, proxy, reduce samples. |
| Missing fonts/effects | Environment mismatch | Build project audit scripts. |

Related: [ExtendScript](../ExtendScript/object-model.md), [Performance](../Performance/optimization.md).
