# Precomposition Strategies

Status: **Official / Verified / Reference**

## Purpose
Use precomps as engineering boundaries for reuse, cache control, plug-in isolation, matte pipelines, render safety, and template customization.

## Official sources
- Adobe After Effects Help: https://helpx.adobe.com/after-effects/desktop.html
- Render and export basics: https://helpx.adobe.com/after-effects/desktop/render-and-export/basics-of-rendering-and-exporting/basics-rendering-exporting.html

## Strategies
| Strategy | Use case | Benefit | Risk |
|---|---|---|---|
| System precomp | particles, ribbons, typography, glow | isolates complex logic | too much nesting can obscure timing. |
| Matte precomp | alpha/luma masks, reveal maps | reusable matte pipeline | mismatched resolution creates soft edges. |
| Proxy/pre-render comp | heavy 3D, particles, simulation | faster iteration/render fault tolerance | stale proxies if not invalidated. |
| Template precomp | editable branded elements | clean Essential Properties exposure | overexposing controls confuses users. |
| Overscan precomp | blur/glow/distortion edge pixels | prevents clipped effects | larger render size costs memory. |

## API reference
Precompose through layer collection methods when available, or create new comps and move/copy layer structures with managers. Generated frameworks must preserve timing, parent relationships, expressions, mattes, and controller dependencies.

## Common mistakes
- Precomposing without moving all required controllers/mattes.
- Changing comp duration/fps after expressions were authored.
- Applying Collapse Transformations blindly; it changes render behavior.

## Optimization
Pre-render only stable expensive comps; keep source-of-truth comps editable and document proxy invalidation rules.

## Related topics
- [Composition architecture](composition-architecture.md)
- [Rendering pipeline](../Rendering/rendering-pipeline.md)
