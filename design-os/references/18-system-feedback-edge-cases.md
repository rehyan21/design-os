# 18. System feedback and edge cases

Mandatory for every product at component, page, workflow and system levels. Map happy and unhappy paths before delivery. Evaluate default, first-use, loading/skeleton, processing/progress, success, empty/no results, validation/system error, warning, offline, timeout, partial/stale data, permission denied, session expired, unavailable/maintenance, cancellation, disabled, conflicts and rate limits. Choose toast/snackbar for brief noncritical feedback, inline validation for fields, banner for persistent issues, dialog for consequential actions, progress for measurable work, spinner for indeterminate work, skeleton for content loading, empty/error pages and status indicators as appropriate. Consider invalid/long/missing/duplicate inputs, null/zero/large datasets, network interruption, authentication/OTP/lockout, permissions, failed/pending/uncertain transactions, file formats/size/interruption, search/filter conflicts, invalid URLs, unsaved changes, concurrent edits, device constraints, translations, destructive actions and accessibility. Explain what happened and next action; preserve input where safe, avoid blame, provide retry/undo/recovery, prevent duplicate actions, confirm consequential destructive actions, never fake success or progress, never expose sensitive technical details, verify uncertain transaction status before retry, announce important feedback, keep critical messages visible. Test applicable paths and document exclusions and untested cases.

## Practical example
For an uncertain payment result, show pending verification rather than prompting an immediate retry.

## Review checklist
- Verify the applicable rules above against the actual output.
- Record exceptions, evidence and untested behavior.
- Consult [reference library](reference-library.md) selectively; adapt rather than copy.
