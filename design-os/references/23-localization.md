# 23. Localization and internationalization

- Separate translatable strings from code, use stable message keys and locale-aware formatting. Do not concatenate sentence fragments; support plural rules, grammatical variation and interpolation. Use Unicode, appropriate fonts and glyph coverage, language metadata and fallback locale. Distinguish language, region, currency and time zone; do not infer one from another without justification.
- Use logical layout properties (inline/block start/end), correct document direction and bidirectional isolation for mixed text, numbers and identifiers. Mirror directional navigation/icons where meaning requires it; do not mirror logos, media controls or inherently directional data indiscriminately. Support relevant writing modes and native conventions.
- Allow text expansion and wrapping, avoid fixed text containers and truncating essential content. Test long translations, pseudolocalization, RTL, mixed scripts and font fallback. Localize date/time, currency, number grouping, decimal separators, units, names, addresses, phone numbers and input validation as relevant. Preserve canonical values internally and display localized representations.
- Consider cultural imagery, terminology, legal notices and consent requirements. Do not claim translation quality without review; use native-language review for consequential content. If only one locale is requested, build localization-ready foundations proportionate to scope rather than inventing translations. Validate navigation, forms, tables, charts, messages and accessibility in supported locales.
- Research basis: W3C internationalization and web.dev logical properties.

## Practical example
Test Arabic navigation direction and long translated labels without mirroring brand marks.

## Review checklist
- Verify the applicable rules above against the actual output.
- Record exceptions, evidence and untested behavior.
- Consult [reference library](reference-library.md) selectively; adapt rather than copy.
