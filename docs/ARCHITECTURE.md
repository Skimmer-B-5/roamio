# Roamio System Architecture Outline

This document outlines the functional structure of Roamio without exposing implementation details or proprietary scoring algorithms.

**Live Site:** [https://roamiox.vercel.app/](https://roamiox.vercel.app/)

---

## 1. Interface Modules

| Route | Purpose | Key Adaptive Behavior |
| :--- | :--- | :--- |
| `/` | Primary discovery feed | Renders a touch-driven mobile card deck below `1024px` and a split keyboard-driven editorial stage on desktop (`>=1024px`). |
| `/explore` | Global search & discovery | Switches cleanly between spatial place/tag grids and user profile search with debounced queries and infinite pagination. |
| `/create` | Spot submission flow | Guides users through image selection/capture, feed focal-point adjustment, GPS coordinate picking, and tagging. |
| `/account` | Personal dashboard | Displays profile identity, explorer tier progress, saved wishlist, visited history, follow lists, and a slide-out preferences drawer. |
| `/u/[username]` | Public explorer profile | Presents another traveler's shared gallery, influence score, bio, interested tags, and follow actions. |
| `/guide` | Interactive user guide | Automatically highlights touch gestures on mobile and keyboard shortcuts on desktop viewports. |
| `/login` | Authentication | Supports sign-in (email or username), registration, and password recovery with post-auth redirect preservation. |
| `/privacy` | Transparency & terms | Documents data collection boundaries, session cookies, and user data controls. |

---

## 2. Core Private Subsystems (Conceptual Overview)

### Discovery Feed Orchestration
- Aggregates verified place entries with creator attribution, focal-crop hints, engagement totals, and geographic coordinates.
- Supports quick switching across curated categories (`Featured`, `Nature`, `Coastal`, `Cafes`, `Viewpoints`, `Hidden Gems`, `Sunsets`) without re-fetching redundant base metadata.

### Personalization & Tag Affinity Layer
- Maintains lightweight preference signals derived organically from user actions (likes, wishlist saves, and skip behavior).
- Continuously re-orders upcoming unseen candidates client-side while preserving chronological freshness and avoiding repetitive consecutive creators or regions.

### Verified Visits & Community Influence
- Tracks distinct verification actions from visitors who physically check a location and report feedback inside place details.
- Separates casual engagement from verified community influence attributed back to the original explorer.

### Spatial Coordinates & Discovery Rewards
- Validates spot coordinates and derives relative distance context between explorer origin and shared destination for map previews, live routing sheets, and non-linear travel point rewards.

### Media Optimization & Viewport Framing
- Compresses and normalizes large uploaded photographs on the client prior to storage upload while recording focal-point coordinates.
- Applies stored crop coordinates dynamically via `object-position` so both portrait mobile cards and landscape desktop canvases frame subjects accurately.

### Session Caching & Guest Pacing
- Caches active session lookups cleanly across client transitions to eliminate duplicate auth round-trips while keeping state reactive on login/logout.
- Manages lightweight preview pacing for signed-out guests, inviting sign-in cleanly when interactive actions require persistence.

---

## 3. Infrastructure & Security Boundaries

- Row-level authorization, storage buckets, and authentication policies are enforced at the Supabase data layer.
- Environment credentials, API keys, ranking parameters, and internal data-access implementations remain strictly excluded from this public repository.
