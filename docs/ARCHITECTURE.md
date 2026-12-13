# Roamio System Architecture Outline

**Live Site:** [https://roamiox.vercel.app/](https://roamiox.vercel.app/)

This document outlines the functional structure, folder layout, and system boundaries of Roamio without exposing proprietary scoring parameters or credentials.

---

## 1. Repository Layout

```text
roamio/
├── AGENTS.md                # Persistent AI/developer guardrails & stack versions
├── app/                     # Next.js App Router pages, layouts, metadata, and styles
│   ├── page.tsx             # ISR-cached Server Component seeding initial feed
│   ├── explore/             # Place, tag, and traveler search
│   ├── create/              # Photo compression, focal crop, and GPS submission
│   ├── account/             # Authenticated traveler ledger & profile editor
│   ├── u/[username]/        # Public traveler profile
│   ├── guide/               # Device-aware gesture & keyboard guide
│   ├── login/               # Auth flows (sign in, sign up, recovery)
│   └── privacy/             # Privacy & cookie disclosures
├── components/              # Shared UI, swipe deck, desktop stage, dialogs, and maps
├── context/                 # Client state providers (e.g., Zen Mode)
├── docs/                    # Blueprint docs (prd, architecture, schema, rules, phases, tracker)
├── lib/                     # Client data access, caching, media framing, and private logic
└── types/                   # Shared TypeScript interfaces
```

---

## 2. Interface Routes

| Route | Purpose | Key Adaptive Behavior |
| :--- | :--- | :--- |
| `/` | Primary discovery feed | Server-seeded (`revalidate = 30`); renders a touch-driven mobile card deck below `1024px` and a split keyboard-driven editorial stage on desktop (`>=1024px`). |
| `/explore` | Global search & discovery | Switches cleanly between spatial place/tag grids and user profile search with debounced queries, SWR caching, and infinite pagination. |
| `/create` | Spot submission flow | Guides users through image selection/capture, feed focal-point adjustment, GPS coordinate picking, and tagging. |
| `/account` | Personal dashboard | Displays profile identity, explorer tier progress, saved wishlist, visited history, follow lists, and a slide-out preferences drawer. |
| `/u/[username]` | Public explorer profile | Presents another traveler's shared gallery, influence score, bio, interested tags, and follow actions. |
| `/guide` | Interactive user guide | Automatically highlights touch gestures on mobile and keyboard shortcuts on desktop viewports. |
| `/login` | Authentication | Supports sign-in (email or username), registration, and password recovery with post-auth redirect preservation. |
| `/privacy` | Transparency & terms | Documents data collection boundaries, session cookies, and user data controls. |

---

## 3. Core Subsystems (Conceptual Overview)

- **Discovery Feed & Edge Seeding:** Server Component fetches an edge-cached public feed seed (`revalidate = 30`) so initial HTML arrives with the first places and hero image URL, then hydrates personalized client ranking and user like state in parallel.
- **Personalization & Tag Affinity:** Derives lightweight preference signals from user interactions and smoothly re-orders unseen feed candidates client-side.
- **Verified Visits & Community Influence:** Tracks real-world visit check-ins separately from casual likes, attributing verified influence back to spot creators.
- **Media Optimization & Focal Framing:** Compresses photos client-side prior to upload and stores normalized `feed_crop` coordinates applied via `object-position` across portrait and landscape containers.
- **Session Caching & Guest Pacing:** Caches active auth sessions across client transitions to avoid redundant network waterfalls and manages guest preview pacing cleanly.

---

## 4. Security & Deployment Boundaries
- Row-Level Security (RLS), storage bucket policies, and authentication are enforced at the Supabase data layer.
- Only `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` are exposed to the browser; all `.env*` files remain excluded from Git.
- Hosting runs on Vercel with automatic static/ISR optimization and edge caching.
