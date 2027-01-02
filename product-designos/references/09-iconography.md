# 9. Iconography

Functional web icons must be SVG, not PNG/JPEG/WebP, emoji, Unicode substitutes or icon fonts. Native vector symbols are acceptable on native platforms. Default Lucide for compatible web SaaS/dashboard projects; alternatives in reference library. Choose one coherent primary family, consistent geometry, stroke, optical alignment and semantic filled/outline usage. Typical base 24×24; token sizes 12/16/20/24/32/40/48; gaps 4/8/12. Use currentColor and semantic tokens, preserve aspect ratio, import only needed icons, verify license. Custom SVG must match family. Reusable Icon and IconButton; accessible names for icon-only controls, decorative icons hidden from assistive tech, RTL mirroring when appropriate. Touch target independent of icon size (prefer 44pt iOS/48dp Android).

## Practical example
Use an SVG eye icon with an accessible Show password label; keep the target larger than the glyph.

## Review checklist
- Verify the applicable rules above against the actual output.
- Record exceptions, evidence and untested behavior.
- Consult [reference library](reference-library.md) selectively; adapt rather than copy.
