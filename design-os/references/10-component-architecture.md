# 10. Components

Define anatomy, slots, properties, sizes, variants, states, tokens, behavior, content constraints, accessibility, keyboard behavior, responsive rules, usage and tests. Reuse buttons, inputs, radios, checkboxes, toggles, selects, navigation, cards, tables, dialogs, alerts and other applicable patterns. Use shadcn/ui selectively for compatible web apps, especially SaaS, CRM and dashboards; customize semantic theme, avoid default-template appearance, verify accessibility independently and avoid unnecessary dependencies. Native platforms use suitable native components. App shells separate header, scrollable content, primary navigation and sticky actions; respect safe areas and keyboard. Buttons distinguish primary, secondary, tertiary and destructive actions; sizes and icons use tokens; prevent duplicate submissions.

For compatible web stacks, consult [animated component primitives](foundations/motion.md#animated-component-primitives) selectively (especially SaaS and dashboards). Preserve existing component APIs, tokens, states, keyboard semantics and accessibility; verify licensing and framework compatibility before adoption.

For Figma component creation, follow [Figma design standards](26-figma-design-standards.md); native component and instance verification is mandatory.

## Practical example
A button accepts appearance, size, loading, disabled and icon slots; document keyboard activation.

## Review checklist
- Verify the applicable rules above against the actual output.
- Record exceptions, evidence and untested behavior.
- Consult [reference library](reference-library.md) selectively; adapt rather than copy.
