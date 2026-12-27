# Grounded Scientific Design System

Canonical source of truth for Grounded Scientific's visual identity, CSS tokens, Tailwind v4 theme, vector brand mark, and component rules (**Direction A · shadcn/ui Restraint**, `v1.0.0`).

## Contents

- [`tokens.css`](./tokens.css) — Framework-agnostic `:root` and `.dark` CSS custom properties (`shadcn/ui`-compatible).
- [`tailwind.css`](./tailwind.css) — Tailwind CSS v4 `@custom-variant dark` and `@theme inline` mappings.
- [`assets/brand-mark.svg`](./assets/brand-mark.svg) — Grounded Scientific vector mark (`viewBox="0 0 100 100"`).
- [`DESIGN.md`](./DESIGN.md) — Palette, contrast notes, typography scale, navigation rules, and Tailwind component recipes.

## Installation

### From GitHub (Recommended for CI/CD, Cloud Run, Railway & Vercel)

```bash
npm install github:grounded-scientific/grounded-design-system#v1.0.0
```

### Local Sibling Repo

```bash
npm install ../grounded-design-system
```

Or in `package.json`:

```json
{
  "dependencies": {
    "@grounded-scientific/design-system": "github:grounded-scientific/grounded-design-system#v1.0.0"
  }
}
```

## Usage

### Tailwind CSS v4 Apps

```css
@import "tailwindcss";
@import "@grounded-scientific/design-system/tailwind.css";

@layer base {
  * {
    @apply border-border;
  }
  body {
    @apply bg-background text-foreground font-sans antialiased;
  }
}
```

### Plain CSS / Static HTML Generators

```css
@import "@grounded-scientific/design-system/tokens.css";
```

For single-file shareable HTML reports, inline `tokens.css` and `assets/brand-mark.svg` directly at build time.

## Updating

Edit tokens in `tokens.css` and guidelines in `DESIGN.md`, bump `version` in `package.json`, tag a new release (e.g., `v1.1.0`), and update consuming projects.
