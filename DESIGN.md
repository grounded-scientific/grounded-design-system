# Grounded Scientific Design System (v1.0.0)

Direction: **A · shadcn/ui Restraint** — calm, legible interfaces built around crisp `1px` hairline borders, `6px` (`rounded-md`) radii, sentence-case typography, and softened Deep Slate + Sage semantic tokens.

## Core Principles

1. **Clarity over ornament.** No dot-grid background overlays, no offset brutalist drop shadows, no decorative corner squares, and no heavy `font-black uppercase` blocks.
2. **Simple navigation.** Keep the persistent header to one slim row (`56px` / `h-14`): Brand left; `Services`, `About`, `Contact`, compact Light/Dark toggle, and a single `Book intro call` CTA right. No hover dropdowns; social and academic profile links (`Email`, `LinkedIn`, `GitHub`, `Scholar`, `ORCID`) live in the footer and contact page.
3. **Show evidence together.** Avoid auto-rotating carousels that hide metrics behind quotes or vice versa. Present metrics and testimonials side by side in a static proof strip.
4. **Accessible light & dark modes.** Default to OS preference (`prefers-color-scheme`), allow manual override persisted in `localStorage` (removing the key when returning to OS preference), and set `color-scheme` on `<html>` before paint to prevent flashing.

## Semantic Color Tokens

All tokens live in [`tokens.css`](./tokens.css) and map into Tailwind CSS v4 via [`tailwind.css`](./tailwind.css).

| Token | Light (`:root`) | Dark (`.dark`) | Role & WCAG Note |
|---|---|---|---|
| `--background` | `#FFFFFF` | `#0B0F10` | Primary page canvas |
| `--foreground` | `#1C2E36` | `#E6ECEE` | Body & heading text (high contrast on background/card) |
| `--card` | `#FFFFFF` | `#101618` | Hairline cards, panels, dialogs |
| `--card-foreground` | `#1C2E36` | `#E6ECEE` | Text inside cards |
| `--muted` | `#F4F6F5` | `#141C1F` | Secondary sections, table headers, subtle pills |
| `--muted-foreground` | `#52635F` | `#94A5A9` | Supporting copy, metadata, inactive links (AA on background & muted) |
| `--border` | `#E4E8E6` | `#222E32` | `1px` structural hairlines & dividers |
| `--input` | `#DCE2DF` | `#263439` | Form field borders |
| `--primary` | `#1C2E36` | `#E6ECEE` | Primary CTA fill & strong UI emphasis |
| `--primary-foreground` | `#FFFFFF` | `#0B0F10` | Label on primary CTA |
| `--sage` | `#4A6F5E` | `#7FA996` | Brand accent, active nav indicator, verification states (AA contrast) |
| `--sage-subtle` | `#EEF3F0` | `rgba(127,169,150,0.14)` | Soft highlight surface for category/status badges |
| `--destructive` | `#B91C1C` | `#F87171` | Error states & critical gaps |
| `--ring` | `#4A6F5E` | `#7FA996` | `:focus-visible` ring color |
| `--radius` | `0.375rem` (`6px`) | `0.375rem` (`6px`) | Base radius (`sm: 4px`, `md: 6px`, `lg: 8px`) |

## Typography Scale

Use **sentence case** for navigation, headings, buttons, labels, and badges. Reserve **JetBrains Mono** strictly for indices (`01`), metrics (`35+`), DOIs, citations, and code/log snippets.

| Role | Font | Size | Weight | Tracking / Leading |
|---|---|---|---|---|
| Page hero `h1` | Inter | `36–48px` (`text-3xl sm:text-5xl`) | `600` (SemiBold) | `-0.03em` / `1.1` |
| Section `h2` | Inter | `24–30px` (`text-2xl`) | `600` (SemiBold) | `-0.025em` / `1.2` |
| Card / subsection `h3` | Inter | `16–18px` (`text-base`–`text-lg`) | `600` (SemiBold) | `-0.015em` / `1.3` |
| Body lead | Inter | `16–18px` (`text-base sm:text-lg`) | `400` (Regular) | `normal` / `1.6` |
| Body default | Inter | `14–15px` (`text-sm`) | `400` (Regular) | `normal` / `1.6` |
| Buttons & nav links | Inter | `12–14px` (`text-xs`–`text-sm`) | `500` (Medium) | `normal` |
| Indices, metrics, citations | JetBrains Mono | `12–14px` (large stats `24–30px`) | `500–600` | tabular numeric |

## Component Class Recipes (Tailwind v4)

- **Header**: `sticky top-0 z-50 h-14 border-b border-border bg-background/95 backdrop-blur supports-[backdrop-filter]:bg-background/80`
- **Primary Button**: `inline-flex h-10 items-center justify-center rounded-md bg-primary px-5 text-sm font-medium text-primary-foreground transition-opacity hover:opacity-90 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring`
- **Secondary Button**: `inline-flex h-10 items-center justify-center rounded-md border border-border bg-card px-4 text-sm font-medium text-foreground transition-colors hover:bg-muted focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring`
- **Hairline Card**: `rounded-md border border-border bg-card p-6 transition-colors hover:border-sage/60`
- **Category / Status Pill**: `inline-flex items-center gap-1.5 rounded-full bg-muted px-2.5 py-0.5 text-xs font-medium text-muted-foreground` (or `bg-sage-subtle text-sage` for brand/verified accent)
- **Proof Strip**: `border-y border-border bg-muted/60 py-12` containing a 12-col split: 3 metrics (`font-mono`) on the left, client `<blockquote>` card on the right.
- **Data Table**: Outer `overflow-x-auto rounded-md border border-border bg-card`, header row `bg-muted/60 text-xs font-medium text-muted-foreground border-b border-border`, body `divide-y divide-border text-sm`.
- **Accordion (`<details>`)**: `rounded-md border border-border bg-card`, summary `flex cursor-pointer items-center justify-between p-5 text-sm font-medium text-foreground hover:bg-muted/40`.
- **Form Input / Textarea**: `w-full rounded-md border border-input bg-background px-3 py-2 text-sm text-foreground placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring`

## Icons

Use [`lucide-react`](https://lucide.dev/) with `strokeWidth={1.75}` (`w-4 h-4` inline, `w-5 h-5` in cards). Do not load Material Symbols alongside Lucide.

## Adopting in Docs, Slides & Proposals

- Page canvas: Pure white `#FFFFFF`; callout / quote panels: `#F4F6F5` with `1px` `#E4E8E6` border.
- Headings: Inter SemiBold, sentence case, `#1C2E36`.
- Body: Inter Regular, `#1C2E36` (`#52635F` for captions, footnotes, and table headers).
- Accent: `#4A6F5E` for section labels, checkmarks, links, and active status indicators.
- Code/metrics: JetBrains Mono.
