# 11. Component states

Every component must define, implement and test all applicable states and combinations: default, hover, pressed, active, focus-visible, enabled, disabled, read-only, selected/unselected, checked/unchecked/indeterminate, neutral/error/warning/success, loading/submitting/uploading, empty/filled/no results/overflow, expanded/collapsed/open/closed, offline/failed/completed/unavailable. Define precedence (e.g. focused invalid, checked disabled). Buttons: interaction/loading/disabled; inputs: empty/filled/focus/error/read-only/disabled; radio/checkbox/toggle: selection and disabled/focus; selects/autocomplete: open/closed/loading/no results/error; tabs/nav: active/focus/disabled; tables: sort/filter/selection/loading/empty/error; uploads: progress/cancel/retry/error; dialogs: open/closed/confirmation; tooltips: show/hide/focus. Do not force irrelevant states. Support mouse, touch and keyboard, no essential hover-only behavior, semantic roles/names and state announcements.

## Practical example
Test focused-invalid inputs, checked-disabled radios and loading buttons that prevent duplicate activation.

## Review checklist
- Verify the applicable rules above against the actual output.
- Record exceptions, evidence and untested behavior.
- Consult [reference library](reference-library.md) selectively; adapt rather than copy.
