# 17. Motion and interactions

Motion must communicate feedback, continuity, direction or meaningful brand expression. Use natural acceleration/deceleration, inertia, friction, spring and damping where appropriate; avoid excessive overshoot. Tokenize duration, easing, delay and spring parameters. Duration tokens: instant 0, fast 100, quick 150, normal 200, moderate 250, max 300ms. Press 50–100, hover 100–150, checkbox/radio 100–200, toggle/dropdown 150–250, accordion/dialog/drawer/page/hero 200–300ms. Linear for continuous progress, ease-in for exit, ease-out for entry, ease-in-out for repositioning, spring for gestures. Preserve spatial continuity; allow interruption/reversal where appropriate. Immediate acknowledgement, accurate progress, no task-blocking decoration, native scrolling, restrained staggering, performant transform/opacity where appropriate, reduced motion, pause applicable continuous animation, test devices. Banking/healthcare/enterprise generally restrained; creative sites may be expressive. No mandatory animation dependencies.

## Default activation and duration policy
Public-facing website design always consults this module. Use creative but purposeful reveals, text transitions, hover/press feedback and interactive elements. Dashboards and applications use restrained functional motion. Use simple SVG/CSS chart drawing, smooth curve reveals, donut/pie fills and bar growth where useful. Consult Origin Kit, Motion Sites, Kawai Text Animation, Motion and GSAP selectively via the reference library. Prefer CSS/SVG when sufficient; avoid unnecessary dependencies. Avoid excessive bounce, spin, parallax and decorative motion in productivity interfaces. All finite UI transitions and reveal sequences, including stagger delays and spring settling, must finish within 300ms. Continuous progress indicators are not finite transitions; never fabricate progress or delay actions. Honor reduced-motion preferences and preserve immediate access to content.

For page or route transitions, consult [page-transition references](foundations/motion.md#page-transitions) selectively. Adapt suitable patterns to the existing 300ms budget, reduced-motion preferences and uninterrupted navigation. Verify licensing before using demo code.

For component-state transitions and micro-interactions, consult [animated component primitives](foundations/motion.md#animated-component-primitives) selectively. Keep functional motion within the existing 300ms and reduced-motion rules; do not add a dependency or animate all components by default.

## Practical example
Use a short ease-out entrance for a menu; remove nonessential movement under reduced motion.

## Review checklist
- Verify the applicable rules above against the actual output.
- Record exceptions, evidence and untested behavior.
- Consult [reference library](reference-library.md) selectively; adapt rather than copy.
