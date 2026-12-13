# Delivery Phases (`phases.md`)

## Phase 1 — Core Platform & Auth
- Supabase auth, profile creation/editing, spot creation (`/create`) with focal crop & map pin picker, mobile swipe deck (`/`), and location detail/route sheets.

## Phase 2 — Discovery, Desktop Stage & Polish
- Full desktop editorial split view (`>=1024px`) with keyboard shortcuts, `/explore` unified search, `/u/[username]` profiles, `/guide`, `/privacy`, and faceted `RoamioMark` brand icon.

## Phase 3 — UI Refinement & Layout Discipline
- Unslop visual audit across PC and mobile views, bounded mobile flex viewport, accessible dialogs/focus rings, balanced `/explore` header, and device-aware `/guide` defaults.

## Phase 4 — Performance & Repository Hygiene
- Edge-cached SSR initial feed (`revalidate = 30`), parallel auth/feed fetching, Supabase `<link rel="preconnect">`, bounded image preloading, in-memory SWR navigation cache, persistent blueprint docs (`AGENTS.md`, `docs/*`), and sanitized public GitHub outline.
