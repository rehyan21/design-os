# 25. Quality assurance and release gate

- Define acceptance criteria before implementation; trace each requirement to design or implementation evidence. Prioritize by user impact, severity and risk. Test critical tasks end-to-end including happy, unhappy and recovery paths, permissions, data extremes, concurrency, network failures and destructive actions. Use realistic test data without exposing personal information.
- Audit visual craft: alignment, 4px spacing, token reuse, typography, hierarchy, contrast, icons, imagery, density, consistency, component states and anti-generic product specificity. Compare rendered output with design intent at representative widths, zoom levels, orientations and themes. Check clipping, overflow, long content, localization and keyboard/safe-area behavior.
- Audit accessibility against applicable WCAG 2.2 AA criteria: automated checks plus manual keyboard, focus, labels, screen reader where available, contrast, text resizing/reflow, reduced motion and feedback announcements. Automated results alone do not establish conformance. Record scope, sample, tools, failures and untested criteria.
- Test functional behavior, browser/device compatibility, performance, visual regression and integration where relevant. For usability studies define representative tasks, success criteria, completion, errors and qualitative observations; do not invent participants or results. Separate observed evidence from hypotheses.
- Record each check as pass, fail, not tested or not applicable with evidence and rationale. Fix critical blockers before calling a product ready; report unresolved defects and limitations. For design-only work distinguish specified behavior from implemented/tested behavior. For prototypes distinguish simulation from production. Provide concise release notes and next actions; never assert certification or production readiness without evidence.
- Research basis: W3C accessibility evaluation guidance and WCAG-EM; NN/g task-based usability testing.

For design-tool outputs, verify the [design acceptance gate](26-figma-design-standards.md#evidence-based-acceptance-gate) against actual node types, bindings and visible library organization. Verify both required pre-build style and reference decisions for new designs. For direct builds, verify actual shared code components, icon reuse and centralized token bindings in source; do not mistake repeated markup or visually similar styles for reuse.

## Motion release checks
Verify website motion guidance was loaded and purposeful interactions specified. Verify dashboards use restrained, accurate chart motion where appropriate. Inspect computed durations, delays and spring settling: finite UI transitions and staggered sequences must complete within 300ms. Check centralized tokens, immediate interaction, interruption, reduced-motion alternatives, keyboard/touch behavior, chart accuracy and rendering performance. Record actual test evidence or mark not tested; do not claim runtime validation from specifications alone.

## Usage report
At the end of each completed design/build request, append a concise token-usage line or table. Report only actual, user-visible, authorized usage metrics supplied by the host or API (input, output, total and scope if available; distinguish turn/task totals and separate tool credits). If only partial counts are available, label them partial; never invent totals, estimates, cost or private/internal metrics. If not exposed, state "Token usage: not available in this environment." Do not add repeated usage reports to intermediate discovery rounds; use the host usage view if available. Keep the report small to avoid unnecessary token overhead.

## Practical example
Record keyboard testing as not tested if unavailable; do not mark it passed based on screenshots.

## Review checklist
- Verify the applicable rules above against the actual output.
- Record exceptions, evidence and untested behavior.
- Consult [reference library](reference-library.md) selectively; adapt rather than copy.
