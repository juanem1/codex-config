# Brand UI

Use Brand UI for marketing and editorial surfaces: landing pages, pricing, hero sections, product storytelling, docs marketing shells, and campaign pages.

## Setup

Install the package:

```bash
npm install @primer/react-brand
```

Load the global stylesheet at the earliest render point:

```tsx
import '@primer/react-brand/lib/css/main.css'
import {ThemeProvider} from '@primer/react-brand'

export function Root({children}: {children: React.ReactNode}) {
  return <ThemeProvider>{children}</ThemeProvider>
}
```

Load the Primer Brand font assets when the design should match the default typography more closely:

```tsx
import '@primer/react-brand/fonts/fonts.css'
```

## Composition rules

- Start from Brand UI components before hand-rolling marketing sections.
- Reach for the documented section-level components such as `Hero`, `River`, `CTA Banner`, `FAQ`, `Pricing options`, `Testimonial`, `Timeline`, and related layout pieces.
- Prefer Brand UI when the page needs narrative flow and large visual sections rather than dense product controls.
- Avoid mixing Brand UI components into dense application chrome unless the user explicitly asks for that hybrid look.

## Theming

- Wrap the root with `ThemeProvider`.
- Keep the required stylesheet import in place; Brand theming depends on both CSS variables and the provider.
- Use Brand UI defaults first, then layer small customizations instead of replacing the visual system.

## Icons

- Use Octicons when the design should stay visually close to GitHub.
- If the Brand UI `Icon` component fits the need, prefer it over bespoke wrappers.

## Official docs

- Brand getting started: https://primer.style/brand/introduction/getting-started/
- Brand components: https://primer.style/brand/
- Brand `Icon`: https://primer.style/brand/components/Icon/
