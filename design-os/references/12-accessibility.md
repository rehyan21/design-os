# 12. Accessibility

Target WCAG 2.2 AA for web and applicable native conventions. Normal text contrast 4.5:1, large 3:1, required nontext 3:1. No color-only communication. Prefer 44×44 targets; WCAG AA minimum 24×24 CSS px subject to exceptions. Keyboard access, logical order, visible unobscured focus, no traps; alternatives to dragging/gestures. Semantic HTML/native accessibility APIs, accessible names/roles/values, labels, instructions, errors, dynamic announcements, meaningful alt text, accessible dialogs and navigation. Support 200% text resizing, 320 CSS px reflow subject to exceptions, user text spacing, reduced motion and safe flashing limits. Test contrast, targets, keyboard, screen reader where possible, reflow, forms and motion; document violations and untested areas. Never claim compliance solely from visual or automated checks.

## Practical example
Navigate a dialog by keyboard, verify focus return and test meaningful error announcements.

## Review checklist
- Verify the applicable rules above against the actual output.
- Record exceptions, evidence and untested behavior.
- Consult [reference library](reference-library.md) selectively; adapt rather than copy.
