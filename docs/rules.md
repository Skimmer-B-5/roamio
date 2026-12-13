# Engineering & UI Rules (`rules.md`)

## 1. Visual & Unslop Discipline
- Keep the grounded obsidian palette (`#07080c` canvas, `#0e1118` surface, `#141822` elevated surface, `#7dd3fc` sky accent, `#fbbf24` amber beacon).
- Avoid multi-hue background radial glow washes, decorative blur halos behind cards, generic `Sparkles` icons, and `animate-pulse` on UI badges/dots.
- Reserve frosted translucency (`liquid-glass-*`) for overlays sitting over photography; keep form and settings cards matte and readable.

## 2. Layout & Accessibility
- Mobile viewports (`<1024px`) must stay bounded inside `h-[100dvh]` flex columns (`flex-1 min-h-0`) with safe-area clearance above `BottomTab` (`zero` horizontal overflow).
- Interactive elements must be native `<button>` or `<a>` tags (never clickable `<div>`s without button semantics), with visible `:focus-visible` outlines and `role="dialog"` / `aria-modal="true"` on overlays.
- Always generate unique SVG `<defs>` IDs with React `useId()` in reusable icon marks (`RoamioMark`).

## 3. Performance & Caching
- Never block initial `/` rendering behind a full-screen spinner when SSR seed data is available.
- Never await auth resolution sequentially before starting public data queries; run `Promise.all` or read from `authCache`.
- Keep image preloading bounded (immediate next 2 cards + small idle window) and mark active hero images `fetchPriority="high"` + `loading="eager"`.

## 4. Git & Environment Safety
- Never commit `.env*`, `.vercel/`, or private credentials.
- Never hardcode service-role keys or private API secrets in client-accessible modules.
- Verify `npm run lint`, `npx tsc --noEmit`, and `npm run build` before deploying.
