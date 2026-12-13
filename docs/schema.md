# Conceptual Data Schema (`schema.md`)

This document describes Roamio's high-level Postgres/Supabase entities and relationships without exposing internal SQL policies or secret keys.

## Core Entities

### `users`
- `id` (UUID, PK, linked to Supabase Auth)
- `username` (text, unique)
- `name`, `bio`, `location`, `avatar_url` (profile metadata)
- `interested_tags` (`text[]`)
- `travel_points`, `auth_points` (numeric progression & verified influence totals)

### `media`
- `id` (UUID, PK)
- `user_id` (UUID, FK -> `users.id`)
- `username` (denormalized display handle)
- `media_url` (public object storage URL)
- `place_name`, `description`
- `latitude`, `longitude` (spatial coordinates)
- `tags` (`text[]`)
- `feed_crop` (`jsonb`: `{ x, y, width, height }` normalized focal framing)
- `travel_points` (numeric discovery reward)
- `created_at` (timestamp)

### Engagement & Social Tables
- `likes` (`media_id`, `user_id`) — place appreciation
- `saved_media` (`media_id`, `user_id`) — personal travel wishlist
- `comments` (`id`, `media_id`, `user_id`, `username`, `content`, `created_at`)
- `follows` (`follower_id`, `following_id`) — traveler follow graph
- `media_tags_flat` (`media_id`, `tag`) — flattened tag index for fast search

## Storage Buckets
- `media`: compressed field photography uploaded from `/create`
- `avatars`: cropped traveler profile images uploaded from `/account/edit`

## Auth & Security Boundaries
- Public read access is scoped to published places and public traveler profiles.
- Writes (posting spots, liking, saving, commenting, following, profile updates) require an authenticated Supabase session validated by Row-Level Security (RLS).
