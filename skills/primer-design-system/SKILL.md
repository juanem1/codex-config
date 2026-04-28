---
name: primer-design-system
description: Use when Codex needs to implement, refactor, or review UI with GitHub's Primer design system. Covers Primer React (`@primer/react`), Primer Brand (`@primer/react-brand`), Octicons, ThemeProvider and BaseStyles setup, component selection, theming, and GitHub-like product or marketing surfaces in React or Next.js.
---

# Primer Design System

Use this skill to build with GitHub Primer instead of inventing custom UI primitives. Start by choosing the correct Primer family, then wire the root setup correctly, then compose documented components before writing custom wrappers.

## Workflow

### 1. Choose the correct Primer family

- Use Product UI for application surfaces such as settings, dashboards, tables, lists, forms, overlays, navigation, and dense task flows.
- Use Brand UI for marketing and editorial surfaces such as homepages, pricing, feature storytelling, testimonials, and product narrative pages.
- Keep one Primer family per surface unless the user explicitly asks to mix them.
- If the user only says "Primer", infer the family from the surface type and state the choice briefly before coding.

Read the matching reference before editing code:

- Product UI: [`references/product-ui.md`](references/product-ui.md)
- Brand UI: [`references/brand-ui.md`](references/brand-ui.md)

### 2. Establish the root setup first

- Set up the package imports, root provider, and required CSS before changing leaf components.
- For Product UI, install `@primer/react` and `@primer/primitives`, import a Primer theme stylesheet, and wrap the app with `ThemeProvider` and `BaseStyles`.
- For Brand UI, install `@primer/react-brand`, import `@primer/react-brand/lib/css/main.css` early, optionally load the font stylesheet, and wrap the app with `ThemeProvider`.
- If the app already has Primer providers, reuse the existing entry point instead of adding another root wrapper.
- If Product UI uses `colorMode="auto"` in an SSR app, include `preventSSRMismatch`.

### 3. Prefer documented components over custom clones

- Reach for Primer components before creating custom buttons, fields, dialogs, page headers, tabs, nav, or layout primitives.
- Treat Primer components as presentational building blocks. Keep data fetching, mutations, analytics, and app-specific state in wrappers owned by the application.
- Use Octicons for GitHub-style iconography before introducing unrelated icon sets.
- Compose from existing Primer components when a page pattern is missing. Only create a new local primitive when the docs do not cover the need.

### 4. Style through Primer tokens and theming

- Prefer theme-aware Primer APIs and documented component props over hard-coded color, spacing, radius, and shadow values.
- Extend the default theme instead of replacing it wholesale when customization is required.
- Avoid mixing ad hoc styling decisions with Primer tokens when the design should feel native to GitHub.
- Preserve Primer's accessibility and density goals: clear hierarchy, responsive layouts, compact controls, and strong keyboard behavior.

### 5. Verify against the current docs

- Open the exact page on `https://primer.style` for the component or pattern you are about to use.
- Confirm current prop names, required wrappers, CSS imports, and theming constraints before shipping.
- Use the local reference files to choose the correct doc section quickly, not as a replacement for current official docs.

## Common Requests

- "Build a GitHub-style settings page" -> Use Product UI.
- "Replace this custom form with Primer components" -> Use Product UI.
- "Create a landing page with GitHub's design language" -> Use Brand UI.
- "Add GitHub-like icons and theming" -> Use the matching Primer family and Octicons.

## Guardrails

- Do not recreate core Primer primitives from scratch when an official component already exists.
- Do not assume Primer components should own business logic.
- Do not hard-code color values for theme-sensitive UI when Primer tokens or color-scheme helpers exist.
- Do not copy outdated examples from memory when the current docs are available.
