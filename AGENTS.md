# Roamio — Agent & Repository Guide (`AGENTS.md`)

**Live App:** https://roamiox.vercel.app/

Read this file together with `docs/prd.md`, `docs/ARCHITECTURE.md`, `docs/schema.md`, `docs/rules.md`, `docs/phases.md`, and `docs/tracker.md` before making changes so every edit aligns with Roamio's architecture and visual identity.

## Stack & Versions
- **Next.js:** `16.1.1` (App Router, Turbopack, ISR `revalidate`)
- **React:** `19.2.3` (`useSyncExternalStore` for SSR-safe client reads; avoid synchronous `setState` inside `useEffect`)
- **TypeScript:** `5.x` (`strict: true`)
- **Tailwind CSS:** `4.x` (`@import "tailwindcss";` + `@theme` in `app/globals.css`)
- **Supabase:** `@supabase/supabase-js` `^2.89.0` (Auth, Postgres, Storage)
- **Maps:** `leaflet` `^1.9.4`, `react-leaflet` `^5.0.0`, `leaflet-routing-machine` `^3.2.12` (always load dynamically with `ssr: false`)
- **Hosting:** Vercel

## Non-Negotiable Guardrails
1. **Preserve Roamio Identity:** Dark obsidian ink (`#07080c` / `#0e1118` / `#141822`), faceted compass star mark (`RoamioMark`), mobile swipeable card deck (`<1024px`), desktop editorial split stage (`>=1024px`), and Zen Mode.
2. **Never Expose Secrets or Private Algorithms:** Keep `.env*` and `.vercel/` untracked. Public repo/docs describe architecture conceptually without publishing private ranking weights or internal credentials.
3. **SSR & Hydration Safety:** Public initial feeds must render identically on server and first client pass; read `localStorage` or `window.matchMedia` via `useSyncExternalStore` or post-mount effects.
4. **Performance Budget:** Keep initial `/` SSR-seeded (`revalidate = 30`), parallelize auth checks with queries, and limit eager image prefetching to immediate next cards so the hero photo loads first.

## Fresh Reference Docs
- Next.js 16 App Router & Caching: https://nextjs.org/docs/app
- React 19 Hooks & `useSyncExternalStore`: https://react.dev/reference/react/useSyncExternalStore
- Tailwind CSS v4 Theme & Utilities: https://tailwindcss.com/docs
- Supabase JS v2 Reference: https://supabase.com/docs/reference/javascript/introduction
