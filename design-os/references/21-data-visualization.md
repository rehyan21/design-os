# 21. Data visualization and dashboards

- Begin with the decision or question, audience, metric definition, unit, aggregation, denominator, time window, source, freshness and uncertainty. Use a table for exact lookup, KPI for a single meaningful measure, bar for comparison, line for trends, scatter for relationships, histogram for distributions, stacked bar for composition; use pie/donut only for a small meaningful part-to-whole set. Maps require meaningful geographic data. Do not add charts merely to decorate.
- Use truthful scales: bar charts normally start at zero; disclose meaningful axis breaks, log scales and nonzero trend baselines. Avoid misleading dual axes, 3D distortion, inconsistent intervals, area exaggeration and unsupported causal claims. Distinguish zero, missing, suppressed, estimated and provisional data. Show units, labels, time range and relevant comparison baseline. Use consistent precision and locale-aware formatting.
- Define reusable chart tokens for categorical, sequential and diverging palettes, axes, gridlines, typography, markers, tooltip, selection and focus. Avoid color-only encoding; use direct labels, shapes, patterns or line styles. Provide accessible summary and data table/download where appropriate; keyboard-accessible interactions and no hover-only essential information. Test both themes and small viewports.
- Design dashboards around task priority: key metrics, actionable exceptions, trends, details and drill-down. Align filters, show active scope and reset; preserve relevant selections. Handle loading, empty, partial, stale, error and no-results states. Use realistic sample data with internally consistent totals; never fabricate real metrics. Validate chart accuracy, readability, performance and interaction.
- Research basis: IBM Design Language chart selection and anatomy; Helios accessible data visualization.

## Default chart motion
Use subtle, purposeful animation when appropriate: line/curve drawing, pie/donut segment reveals, bar growth from the correct baseline, and smooth data updates. Use ease-out for initial reveals and standard easing for updates; cap complete transitions including stagger at 300ms. Preserve truthful geometry and labels, avoid misleading interpolation or overshoot, and do not replay the entire chart on unrelated updates. Provide immediate final data under reduced motion; keep tooltips, keyboard access and data alternatives usable throughout. Avoid decorative chart motion in critical monitoring when it would obscure changes.

## Practical example
Use a line chart for balance trends, label units and provide an accessible data alternative.

## Review checklist
- Verify the applicable rules above against the actual output.
- Record exceptions, evidence and untested behavior.
- Consult [reference library](reference-library.md) selectively; adapt rather than copy.
