# Latón

**A quiet-luxury design system** — dark emerald + brass, editorial serif. Open source, MIT.

Extracted from the Anfitrión product surface and generalized into a **portable preset**: drop it into any Next.js + Tailwind + shadcn/ui project and it carries the same identity (colors, type, radius) with one command. Reuse it across products — that's the point.

![Latón](./preview.html)

> Open `preview.html` in a browser to see the palette, type scale, and components.

## The identity

| | |
|---|---|
| **Surface** | Dark emerald (`#0F1E19` → `#16362B`), or ivory (`#F5F0E6`) for light sections |
| **Accent** | Brass `#C6A15E` — a single accent, used sparingly. That restraint *is* the luxury. |
| **Type** | [Cormorant Garamond](https://fonts.google.com/specimen/Cormorant+Garamond) (display/serif) · [Outfit](https://fonts.google.com/specimen/Outfit) (body/sans) · [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) (data/labels) |
| **Radius** | `0.9rem` on cards, `999px` on pills |
| **Feel** | Editorial, calm, expensive. Serif headlines do the talking; brass whispers. |

Full values in [`tokens.json`](./tokens.json).

## Use it

**Option A — shadcn registry (recommended).** In any shadcn project:

```bash
npx shadcn@latest add https://raw.githubusercontent.com/cesartorresr/laton-ui/main/registry/laton.json
```

That writes the Latón CSS variables (light + dark) straight into your theme.

**Option B — copy the CSS.** Paste [`theme.css`](./theme.css) into your `app/globals.css`. It's shadcn/Tailwind-v4 compatible (`:root` light, `.dark` dark, plus an `@theme inline` block).

**Fonts** — add to your root layout:

```tsx
import { Cormorant_Garamond, Outfit, JetBrains_Mono } from "next/font/google";
```

## What's here

- [`theme.css`](./theme.css) — shadcn/ui CSS variables, light + dark, ready to paste
- [`tokens.json`](./tokens.json) — raw design tokens (color, font, radius)
- [`registry/laton.json`](./registry/laton.json) — shadcn registry theme item (Option A)
- [`preview.html`](./preview.html) — self-contained visual reference
- [`SETUP.md`](./SETUP.md) — full stack setup (shadcn + Magic UI + tweakcn + animation skills)

## New project from scratch

See [`SETUP.md`](./SETUP.md) for the full recipe — init shadcn, apply this theme, add Magic UI flair, and the animation-review workflow.

## License

MIT — use it, fork it, ship it. No attribution required (but appreciated).
