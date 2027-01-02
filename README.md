# DesignOS

![DesignOS cover](social-preview.png)

**A smarter way to design and build digital products with AI.**

DesignOS is a context-aware AI skill that brings professional product design principles, UX best practices and scalable design systems into AI-assisted design and development workflows.

Built for designers, developers, founders and anyone creating digital products.

**Latest source version:** v0.41 · [MIT License](LICENSE)

[**Find DesignOS on Skills.sh**](https://www.skills.sh/rehyan21/design-os/design-os)

[**Download packaged release v0.40**](https://github.com/rehyan21/design-os/releases/download/v0.40/design-os-v0.40.zip) · [Release notes](https://github.com/rehyan21/design-os/releases/tag/v0.40)

## What can you create?

- Websites, landing pages and portfolios
- iOS, Android and cross-platform mobile apps
- B2B SaaS and enterprise applications
- Dashboards and data visualization
- E-commerce platforms
- Fintech, healthcare, EdTech and other digital products
- Figma designs, prototypes and functional web applications

## What makes DesignOS different?

Instead of immediately generating a generic interface, DesignOS understands your project, explores relevant visual references and confirms your design direction before starting.

## Core capabilities

| Category | What's included |
|---|---|
| Project discovery | Context, platform, industry, audience and preferences |
| Visual exploration | Interactive style selection, reference previews and unlimited exploration |
| Context-aware design | Platform-specific and industry-specific principles |
| Design systems | Reusable components, variables and centralized design tokens |
| Spacing | Consistent 4px grid system |
| Typography | Hierarchy, font pairing, readability and responsive type |
| Color | Semantic colors, palettes and light/dark themes |
| Iconography | Consistent SVG and native vector icons |
| Components | Reusable variants and interactive states |
| Accessibility | WCAG 2.2 AA design target |
| Responsive design | Adaptive layouts across screen sizes |
| UX principles | Established UX laws and behavioral psychology |
| Visual craftsmanship | Distinctive, context-appropriate visual design |
| Anti-generic design | Avoids repetitive and unnecessary AI-generated UI patterns |
| Motion | Purposeful interactions and UI transitions within 300ms |
| System feedback | Loading, success, error, empty and edge-case states |
| Information architecture | Navigation, user journeys and task flows |
| UX writing | Clear, consistent and actionable microcopy |
| Data visualization | Charts, dashboards and analytical interfaces |
| Visual assets | Contextual imagery and illustrations |
| Localization | Internationalization and language adaptability |
| Figma standards | Auto layout, component pages, variants, styles and variables |
| Development standards | Shared code components, centralized styling and handoff |
| Quality assurance | Design validation, consistency and delivery checks |
| Reference library | Curated design inspiration and component resources |

## How it works

1. **Discover** — Understand the project and user requirements.
2. **Explore** — Present relevant visual styles and existing design references.
3. **Confirm** — Let the user select references, explore more or delegate the decision.
4. **Systemize** — Establish reusable design tokens, styles and components.
5. **Design or build** — Create the experience in Figma or code, depending on the available tools.
6. **Validate** — Review responsiveness, accessibility, states, edge cases and overall quality.

### Interactive workflow preview

These screenshots show a DesignOS simulation in ChatGPT. Available interactive controls depend on the host and model.

**1. Project discovery** — Describe the project, choose a platform and provide design preferences.

![Project discovery: project description and platform selection](docs/screenshots/discovery-platform.webp)

<details>
<summary>View more discovery questions</summary>

![Project discovery: industry, audience, theme and color preferences](docs/screenshots/discovery-preferences.webp)

![Project discovery: typography, design references and additional requirements](docs/screenshots/discovery-requirements.webp)

</details>

**2. Visual reference selection** — Review existing design references, preview their visual direction and choose the ones you prefer.

![Visual reference selection with existing website previews and selectable cards](docs/screenshots/visual-references.webp)

**3. Creative direction** — Choose relevant creative treatments and your preferred level of motion.

![Creative direction questionnaire with animation, illustration and motion options](docs/screenshots/creative-direction.webp)

*Reference thumbnails are shown for illustration; their designs and trademarks belong to their respective owners.*

## Installation

DesignOS is designed for use with ChatGPT, Codex, Claude and Claude Code.

Version 0.41 is available through the source-based Skills CLI installation below. The latest packaged ZIP release is v0.40.

Download the installable ZIP from [GitHub Releases](https://github.com/rehyan21/design-os/releases/latest). Choose **design-os-v0.40.zip** under Assets, not the automatically generated source archive. The complete original skill source is included in the ZIP.

### Quick install with Skills CLI

For CLI-compatible agents such as Codex and Claude Code, use the open-source [Skills CLI](https://skills.sh/docs/cli) (requires Node.js; see its documentation for current requirements):

```bash
npx skills add rehyan21/design-os --skill design-os
```

Choose your agent and installation scope when prompted. For a personal installation across projects, add `-g`. Review the skill before use, and start a new agent session if needed. The CLI installs from the GitHub source; the ZIP instructions below remain available for manual installation and ChatGPT.

### ChatGPT

1. Download the DesignOS ZIP.
2. Open Skills in ChatGPT.
3. Select Add and upload the ZIP file.
4. Complete installation and any required review.
5. Select DesignOS when starting a design project.

### Codex

1. Download and extract the DesignOS ZIP.
2. Copy the complete `design-os` folder into either:
   - Personal: `~/.agents/skills/`
   - Project-specific: `.agents/skills/`
3. Start a new session.
4. Invoke the skill using `$design-os`.

### Claude

1. Download the DesignOS ZIP.
2. Enable code execution if required.
3. Open Customize → Skills.
4. Choose the option to upload a custom skill.
5. Upload the ZIP and enable DesignOS.
6. Start a conversation and ask Claude to use DesignOS.

### Claude Code

1. Download and extract the DesignOS ZIP.
2. Copy the complete `design-os` folder into either:
   - Personal: `~/.claude/skills/`
   - Project-specific: `.claude/skills/`
3. Start Claude Code.
4. Invoke the skill using `/design-os`.

Preserve the complete folder structure, including `SKILL.md` and all supporting reference modules.

Official setup guidance: [ChatGPT Skills](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) · [Claude Skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · [Claude Code Skills](https://code.claude.com/docs/en/skills).

## Example prompts

- Use DesignOS to create a modern fintech mobile app.
- Design a responsive B2B SaaS dashboard using DesignOS.
- Create an accessible banking login screen in Figma.
- Review my website against DesignOS principles.
- Build a reusable component library with all interaction states.

## Compatibility

DesignOS is an instruction-based AI skill, not a standalone application. Interactive questionnaires, reference thumbnails, Figma integration and implementation capabilities depend on the selected platform, model, connected tools and permissions. Claude and Claude Code support the skill format; end-to-end DesignOS compatibility on those platforms has not yet been verified.

Accessibility and functionality must be verified against the actual deliverable.

## Feedback and contributions

Have an idea, found an issue or discovered a useful design resource?

- Open a [GitHub Issue](https://github.com/rehyan21/design-os/issues).
- Suggest new design principles or resources.
- Report usability or compatibility problems.
- Star the repository if you find it useful.

## License

DesignOS is distributed under the [MIT License](LICENSE). External resources linked in the skill retain their respective licenses and terms. See [CHANGELOG](CHANGELOG.md) and [CONTRIBUTING](CONTRIBUTING.md) for updates and contribution guidance.

## About

Created by **Rehyan Chamayil**, Senior Product Designer, with approximately 10 years of experience across digital product design, design systems and multiple industries.

Built to help AI create digital products with the discipline and intention of a professional product designer.

Portfolio - https://rehyanc.com/ 
