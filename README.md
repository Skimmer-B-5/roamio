# Roamio

**Live App:** [https://roamiox.vercel.app/](https://roamiox.vercel.app/)

Roamio is a web platform for discovering and sharing real physical places through field photography, interactive maps, and traveler notes — without social feed clutter.

> **Repository Notice:** This public repository provides a high-level architectural outline and feature guide for Roamio. Core application source code and proprietary ranking/scoring algorithms are kept private.

---

## Core Experience

### Mobile & Desktop Adaptive Feeds (`/`)
- **Mobile Swipe Deck:** One-handed card stack supporting directional touch gestures (save to wishlist, skip, open place details/comments, open route map) plus double-tap appreciation and a long-press Zen mode on the brand mark.
- **Desktop Editorial Stage:** Two-column stage pairing framed photography with metadata, category filters, inline mini-map and comments, full keyboard navigation (`J`/`K` or arrow keys, `Space`, `L`, `S`, `M`, `C`, `Z`, `?`), and distraction-free Zen mode.

### Explore & Discovery (`/explore`)
- Instant unified search switching between places (spot titles and descriptive tags) and fellow traveler profiles (`@username`), paired with curated quick-filter tags.

### Field Contribution & Framing (`/create`)
- Client-side photo pre-processing and interactive focal-point cropping so landscape and portrait photos frame cleanly on both mobile decks and desktop views.
- Coordinate selection via interactive map pin placement for route discovery.

### Profiles, Wishlists & Field Guide (`/account`, `/u/[username]`, `/guide`)
- Personal travel ledger tracking shared spots, saved wishlists, verified visits, followers/following lists, and an explorer tier progression badge.
- Slide-out navigation and preferences drawer with Zen mode switch, interactive device-aware Field Guide (touch gestures + keyboard shortcuts), and Privacy Policy (`/privacy`).

---

## System Architecture Outline

A detailed breakdown of Roamio's private modules and data flow is documented in [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md):

1. **Feed Ranking & Personalization Engine** — Multi-signal client prioritization blending fresh community submissions with user interaction affinity.
2. **Spatial & Distance Scoring** — Coordinate-aware location validation and discovery point rewards.
3. **Verified Visit & Influence Loop** — Community check-in feedback loop that separates casual likes from real-world visit verification.
4. **Media Pipeline & Focal Framing** — Pre-upload browser compression paired with stored crop metadata for consistent multi-viewport rendering.
5. **Session, Preloading & Guest Preview Guard** — Cached session resolution, proactive image prefetching, and unauthenticated preview pacing.

---

## Tech Stack

- **Framework:** Next.js (App Router), React, TypeScript
- **Styling:** Tailwind CSS with obsidian ink tokens and native top-layer `<dialog>` overlays
- **Mapping & Routing:** Leaflet + OpenStreetMap tiles
- **Backend & Storage:** Supabase (Authentication, Postgres, Object Storage)
- **Hosting & Telemetry:** Vercel + Vercel Analytics

UI craft refined using [heydamir/unslop](https://github.com/heydamir/unslop) (CC BY 4.0, Damir Sokolovsky).
