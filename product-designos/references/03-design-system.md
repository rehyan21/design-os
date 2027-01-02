# 3. Design system architecture

Create or reuse the design system before screens. Organize foundations, primitives, core components, composites, product patterns, templates and screens. Separate global from domain components. Prefer composition over premature abstraction. Maintain a single source of truth for styles and components. In Figma use variables, styles, components, variants, properties and auto layout; in code use shared theme definitions and reusable components. Use existing components before creating new ones.

For Figma, follow [Figma design standards](26-figma-design-standards.md) for visible component organization, native assets, and evidence.

## Practical example
Compose a transaction card from shared text, status and action components rather than duplicating them.

## Review checklist
- Verify the applicable rules above against the actual output.
- Record exceptions, evidence and untested behavior.
- Consult [reference library](reference-library.md) selectively; adapt rather than copy.
