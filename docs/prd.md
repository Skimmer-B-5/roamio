# Product Requirements Document (`prd.md`)

**Product:** Roamio  
**Live URL:** https://roamiox.vercel.app/

## 1. Vision & Target Audience
Roamio is a location-first discovery platform for travelers, photographers, and local explorers who want to discover and share real physical places through framed photography, GPS coordinates, and concise field notes — without algorithmic social noise.

## 2. Core Features
- **Adaptive Discovery Feed (`/`):**
  - **Mobile (`<1024px`):** Full-viewport, one-handed card swipe deck supporting right (save to wishlist), left (skip), up (details & comments), down (route map), double-tap like, and long-press Zen Mode on the brand mark.
  - **Desktop (`>=1024px`):** Two-column editorial stage pairing framed photography with metadata, category filters (`Featured`, `Nature`, `Coastal`, `Cafes`, `Viewpoints`, `Hidden Gems`, `Sunsets`), inline mini-map/comments drawers, and keyboard shortcuts (`J`/`K`, arrows, `Space`, `L`, `S`, `M`, `C`, `Z`, `?`).
- **Unified Search & Explore (`/explore`):** Search spots by title or `#tag` and switch to fellow traveler profiles (`@username`) with curated quick-filter tags and infinite pagination.
- **Field Contribution (`/create`):** Client-side photo compression, interactive focal-point cropping (`feed_crop`), interactive map coordinate picker, and tag assignment.
- **Traveler Ledger & Profiles (`/account`, `/u/[username]`):** Shared gallery, saved wishlist, visited check-in history, follower/following lists, explorer tier badge, and slide-out preferences drawer (`/guide`, `/privacy`).
- **Interactive Field Guide (`/guide`):** Automatically highlights touch gestures on mobile and keyboard shortcuts on desktop.

## 3. What "Done" Looks Like
- Zero ESLint or TypeScript errors (`npm run lint`, `npx tsc --noEmit`, `npm run build` pass cleanly).
- Mobile (`390x844`, `375x667`) and Desktop (`1440x900`) viewports have zero horizontal overflow, clean safe-area clearance, and accessible native `<dialog>` overlays and keyboard focus indicators.
- Initial `/` load renders SSR/ISR-cached place content immediately with no blocking full-screen spinner.
- Public GitHub repository reflects architectural documentation without exposing secrets or proprietary scoring internals.
