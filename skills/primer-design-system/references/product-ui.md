# Product UI

Use Product UI for app-like surfaces: dashboards, settings, admin pages, tables, filters, forms, navigation, modals, and compact workflows.

## Setup

Install the current packages:

```bash
npm install @primer/react @primer/primitives react react-dom
```

Establish the root setup before touching leaf components:

```tsx
import '@primer/primitives/dist/css/functional/themes/light.css'
import {BaseStyles, ThemeProvider} from '@primer/react'

export function Root({children}: {children: React.ReactNode}) {
  return (
    <ThemeProvider>
      <BaseStyles>{children}</BaseStyles>
    </ThemeProvider>
  )
}
```

Use `@primer/css/dist/primer.css` only when raw HTML elements or markdown should look like GitHub. Use the `markdown-body` class for markdown content.

## Theming

- Put `ThemeProvider` at the application root.
- Use `colorMode="day" | "night" | "auto"` as needed.
- Use `preventSSRMismatch` when rendering `colorMode="auto"` in SSR.
- Prefer documented theme-aware APIs and context values over literal colors.
- Use `dayScheme` and `nightScheme` when a custom light or dark pairing is required.
- Use `useColorSchemeVar` when a custom color must still react to the active scheme.

## Composition rules

- Treat Primer React components as presentational.
- Wrap Primer components with application-specific data and mutations instead of pushing that logic into the component tree.
- Prefer official components such as `ActionList`, `Banner`, `Blankslate`, `Breadcrumbs`, `Button`, `Dialog`, `FormControl`, `PageHeader`, `PageLayout`, `Stack`, `Text`, `TextInput`, and `UnderlineNav` before building custom equivalents.
- Use helper components such as `Stack` for layout and spacing before inventing one-off wrappers.

## Icons

Prefer Octicons for GitHub-consistent iconography.

```bash
npm install @primer/octicons-react
```

- Use decorative icons as hidden from assistive tech.
- Add an accessible name when the icon itself carries meaning.
- Prefer text-plus-icon over icon-only controls unless the action is obvious and labeled elsewhere.

## Official docs

- React getting started: https://primer.style/product/getting-started/react/
- Theming: https://primer.style/product/getting-started/react/theming/
- Philosophy: https://primer.style/product/getting-started/react/philosophy/
- Component index: https://primer.style/product/getting-started/react/
- Octicons code usage: https://primer.style/octicons/code
