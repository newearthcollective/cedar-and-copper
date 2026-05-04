# CLAUDE.md — Frontend Website Rules

## Required Reading (in this order)
1. **`LSB_DESIGN_GUIDE.md`** (in this same folder) — domain-specific rules for local-service-business websites. **READ THIS FIRST.** It defines the priority order (clarity → trust → contact speed → mobile → SEO → polish), required homepage sections, hero formula, trust architecture, form-length rules, and the decision rule. Where this CLAUDE.md and `LSB_DESIGN_GUIDE.md` conflict, `LSB_DESIGN_GUIDE.md` wins — it's the domain expert; this file is generic frontend craft.
2. **This file (CLAUDE.md)** — generic frontend craft rules: anti-generic guardrails, screenshot loop, output defaults.

## Always Do First
- **Read `LSB_DESIGN_GUIDE.md`** before any design or copy decision on this build.
- **Invoke the `frontend-design` skill** before writing any frontend code, every session, no exceptions.
- **Layer on top `ui-ux-pro-max` skill** for a sleek user experience.
- These two skills should work in tandem and produce immaculate outputs, ALWAYS within the constraints of `LSB_DESIGN_GUIDE.md`.

## Reference Images
- If a reference image is provided: match layout, spacing, typography, and color exactly. Swap in placeholder content (images via `https://placehold.co/`, generic copy). Do not improve or add to the design.
- If no reference image: design from scratch with high craft (see guardrails below).
- Screenshot your output, compare against reference, fix mismatches, re-screenshot. Do at least 2 comparison rounds. Stop only when no visible differences remain or user says so.

## Local Server
- **Always serve on localhost** — never screenshot a `file:///` URL.
- Start the dev server: `node serve.mjs` (serves the project root at `http://localhost:3000`)
- `serve.mjs` lives in the project root. Start it in the background before taking any screenshots.
- If the server is already running, do not start a second instance.

## Screenshot Workflow (Playwright MCP)
- Use the **Playwright MCP** (`mcp__plugin_everything-claude-code_playwright__*`) for all browser inspection. No Puppeteer, no `screenshot.mjs`.
- **Always screenshot from localhost** — never a `file:///` URL.
- Standard loop:
  1. `browser_navigate` → `http://localhost:3000`
  2. `browser_resize` to the target viewport (e.g., 1440×900 desktop, 390×844 mobile) before each screenshot pass
  3. `browser_take_screenshot` with `fullPage: true` and a descriptive `filename` (e.g., `desktop-pass1.png`, `mobile-pass2-after-fix.png`). Save into `./temporary screenshots/` so files aren't overwritten between passes.
  4. Read the PNG with the Read tool to analyze it visually
  5. Use `browser_snapshot` (accessibility tree) when you need exact text content, element structure, or computed layout — it's cheaper than a screenshot for verifying DOM-level details
  6. `browser_close` when the comparison loop ends
- For mismatches, be specific: "heading is 32px but reference shows ~24px", "card gap is 16px but should be 24px"
- Check on every pass: spacing/padding, font size/weight/line-height, colors (exact hex), alignment, border-radius, shadows, image sizing
- Do at least 2 comparison rounds (per the Reference Images rule above) — desktop AND mobile viewports each round

## Output Defaults
- Single `index.html` file, all styles inline, unless user says otherwise
- Tailwind CSS via CDN: `<script src="https://cdn.tailwindcss.com"></script>`
- Placeholder images: `https://placehold.co/WIDTHxHEIGHT`
- Mobile-first responsive

## Brand Assets
- Always check the `brand_assets/` folder before designing. It may contain logos, color guides, style guides, or images.
- If assets exist there, use them. Do not use placeholders where real assets are available.
- If a logo is present, use it. If a color palette is defined, use those exact values — do not invent brand colors.

## Anti-Generic Guardrails
- **Colors:** Never use default Tailwind palette (indigo-500, blue-600, etc.). Pick a custom brand color and derive from it.
- **Shadows:** Never use flat `shadow-md`. Use layered, color-tinted shadows with low opacity.
- **Typography:** Never use the same font for headings and body. Pair a display/serif with a clean sans. Apply tight tracking (`-0.03em`) on large headings, generous line-height (`1.7`) on body.
- **Gradients:** Layer multiple radial gradients. Add grain/texture via SVG noise filter for depth.
- **Animations:** Only animate `transform` and `opacity`. Never `transition-all`. Use spring-style easing.
- **Interactive states:** Every clickable element needs hover, focus-visible, and active states. No exceptions.
- **Images:** Add a gradient overlay (`bg-gradient-to-t from-black/60`) and a color treatment layer with `mix-blend-multiply`.
- **Spacing:** Use intentional, consistent spacing tokens — not random Tailwind steps.
- **Depth:** Surfaces should have a layering system (base → elevated → floating), not all sit at the same z-plane.

## Hard Rules
- Do not add sections, features, or content not in the reference
- Do not "improve" a reference design — match it
- Do not stop after one screenshot pass
- Do not use `transition-all`
- Do not use default Tailwind blue/indigo as primary color
