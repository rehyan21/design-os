# 24. Implementation standards and handoff

- Inspect existing stack, architecture, design system, conventions and constraints before changing anything. Reuse compatible components and tokens; choose libraries by compatibility, accessibility, maintainability, license and performance. Do not introduce dependencies or replace frameworks without justification. Keep global foundations separate from domain components and business logic.
- Maintain design-code parity: semantic tokens, component anatomy, properties, variants, states, responsive behavior, interaction contracts and content constraints. In Figma use variables, styles, auto layout and reusable variants; in code use shared themes, typed interfaces where appropriate, semantic elements and composable components. Avoid duplicated styles, magic values and unnecessary abstraction. Document exceptions.
- For direct website/app/product builds, implement real shared code components in the existing framework's appropriate component structure (e.g. components/ui), not repeated markup. Centralize primitive and semantic color, typography, spacing, radius, elevation and motion tokens in a shared theme/token source (CSS custom properties or native equivalent); bind styling to those tokens. Reuse SVG icon components or an established vector icon library, with accessible names as applicable. Compose screens from components with documented variant/state APIs and responsive behavior; avoid one-off hardcoded values or duplicated definitions. Check source and runtime evidence for actual reuse.
- For design-first work, keep portable, semantic names and component contracts so developers can map design variables/styles to implementation tokens and component properties to code APIs later. Do not generate a codebase unless requested; direct-build tasks must produce code, not only design mockups.
- Separate presentation, state and data access appropriately. Define loading, error, cancellation, retries and concurrency behavior. Use server-side validation and authorization for real systems; never expose secrets, store sensitive credentials insecurely or represent simulated authentication/payments as real. Use safe demo data. Preserve existing functionality and avoid destructive changes without authorization.
- Optimize fonts, assets, rendering, network requests and bundle size; measure rather than guess. Prefer native platform behavior, progressive enhancement and reduced motion. For web evaluate LCP, INP and CLS where tooling permits; document measurement conditions and limitations. Use appropriate automated tests and component documentation (e.g. Storybook when useful).
- Handoff includes token map, component inventory, state/flow specs, responsive rules, assets and licenses, setup/run instructions, integration assumptions, acceptance criteria and known gaps. Maintain versioning, change notes, migration/deprecation guidance and ownership proportionate to project scale. Never claim a build or deployment succeeded without evidence.
- Research basis: Carbon modular design system and existing Storybook/token references; performance targets are proposed implementation guidance.

## Practical example
Provide a token map, component contracts, setup instructions and explicit backend assumptions.

## Review checklist
- Verify the applicable rules above against the actual output.
- Record exceptions, evidence and untested behavior.
- Consult [reference library](reference-library.md) selectively; adapt rather than copy.
