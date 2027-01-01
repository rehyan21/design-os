# 4. Tokens

Centralize primitive, semantic and component tokens where appropriate: color, typography, spacing, sizing, radius, border, elevation, icon size/stroke, layout grids, breakpoints, motion, opacity and layering. Map semantic roles to primitives and theme-specific values. Avoid arbitrary hardcoded values and ensure changes propagate. Document justified exceptions. Tokenize component states and focus indicators.

## Mandatory motion tokens
Use centralized duration tokens: motion.instant = 0ms; motion.fast = 100ms; motion.quick = 150ms; motion.normal = 200ms; motion.moderate = 250ms; motion.max = 300ms. Define reusable easing tokens: standard cubic-bezier(0.4,0,0.2,1), enter cubic-bezier(0,0,0.2,1), exit cubic-bezier(0.4,0,1,1). Tokenize delays and spring parameters; cap the complete finite sequence including delays at 300ms. Reduced motion uses instant or non-motion alternatives. Do not hardcode arbitrary durations.

## Practical example
Map color.action.primary to a palette primitive; map button.primary.background to the semantic role if a component token is needed.

## Review checklist
- Verify the applicable rules above against the actual output.
- Record exceptions, evidence and untested behavior.
- Consult [reference library](reference-library.md) selectively; adapt rather than copy.
