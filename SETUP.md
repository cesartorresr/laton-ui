# Setup — full design stack

Stack: **Next.js + shadcn/ui** (base) + **Magic UI** (marketing flair) + **Latón theme** + **animation skills**. All open source / free tier.

> **Reality note:** this recipe is for a **Next.js app**. If your current project is static HTML (like Anfitrión's landing today), you don't need this yet — the static build already ships. Use this when you build the future SaaS product, or your next startup. The Latón preset (step 3) is the portable asset that survives across all of them.

## 0. Requirements
Node 18+. Commands use `npx` (swap for `pnpm dlx` if you prefer pnpm).

## 1. Init shadcn/ui (once per repo)

Existing Next.js + Tailwind app:
```bash
npx shadcn@latest init
```
From scratch (init scaffolds Next.js too — pick the Next.js template):
```bash
npx shadcn@latest init
# Template › Next.js · App Router · alias @/* · CSS variables › yes
```

## 2. Base components
```bash
npx shadcn@latest add button card badge input label dialog tabs accordion avatar separator sheet navigation-menu
# metrics/charts:
npx shadcn@latest add chart
```

## 3. Apply the Latón theme (the portable asset)
```bash
npx shadcn@latest add https://raw.githubusercontent.com/cesartorresr/laton-ui/main/registry/laton.json
```
Or paste [`theme.css`](./theme.css) into `app/globals.css`. **This is what makes any future project look like yours with one flag.**

## 4. Magic UI — marketing flair
Same registry mechanism. Grab the exact command from each component page on magicui.design.
**Always audit third-party registry code before installing** with `--view` (or `--dry-run`):
```bash
npx shadcn@latest add "https://magicui.design/r/marquee.json" --view   # inspect first
npx shadcn@latest add "https://magicui.design/r/marquee.json"          # then install
npx shadcn@latest add "https://magicui.design/r/bento-grid.json"
npx shadcn@latest add "https://magicui.design/r/shimmer-button.json"
```

## 5. Fine-tune the theme (optional)
Use [tweakcn.com](https://tweakcn.com) (open source) to adjust color/type/radius live against shadcn components, then export CSS vars or a registry URL. Save that as your preset. Latón is already a saved preset — tweak from here.

## 6. Animation skills (polish the motion)
Install into your coding agent (Claude Code / Cursor):
```bash
npx skills@latest add emilkowalski/skills
```
- `emil-design-eng` — while building new UI
- `review-animations` — **run before every demo** (audits easing/timing)
- `animation-vocabulary` — ask the agent for exact motion without guessing

## 7. Give your agent context
```bash
npx shadcn@latest info               # what's installed, versions, CSS vars
npx shadcn@latest docs <component>   # API + examples for a component
```
Tell your agent to run `shadcn docs <component>` before writing code with it — fewer prop/import hallucinations.

## Recommended order
1. `init` (1) → 2. Latón theme (3) → 3. base + Magic UI (2, 4) → 4. animation skills (6) → 5. `review-animations` before each demo.
