# Data Contracts — Source Datasets

Version: 1.0
All five datasets are generated synthetically in Phase 2.
Types follow Spark SQL types.

---

## 1. users

| Column | Type | Rule |
|---|---|---|
| user_id | STRING | Primary key. Format: `u_000001`. Unique, not null |
| country | STRING | ISO-2 code: `FR`, `CM`, `US`, `DE`, `NG`, `BR`, `IN`, `GB`, `JP`, `ZA` |
| signup_date | DATE | Between 2018-01-01 and today |
| subscription_type | STRING | One of: `free`, `premium`, `family`, `student` |

Relationships: `user_id` is referenced by `events.user_id`.

---

## 2. genres

| Column | Type | Rule |
|---|---|---|
| genre_id | STRING | Primary key. Format: `g_001`. Unique, not null |
| genre_name | STRING | One of ~20 genres: Pop, Rock, Hip-Hop, Jazz, Classical, Afrobeats, ... |

Relationships: `genre_id` is referenced by `artist_genres.genre_id`.

---

## 3. artists

| Column | Type | Rule |
|---|---|---|
| artist_id | STRING | Primary key. Format: `a_000001`. Unique, not null |
| artist_name | STRING | Not null |
| country | STRING | ISO-2 code, same list as users |

Note: an artist can have **multiple genres**, so genres are linked through a
bridge table `artist_genres` (Phase 7), not a single column here.

---

## 4. tracks

| Column | Type | Rule |
|---|---|---|
| track_id | STRING | Primary key. Format: `t_000001`. Unique, not null |
| track_name | STRING | Not null |
| duration_seconds | INT | Between 30 and 600 |
| release_date | DATE | Between 2000-01-01 and today |
| popularity_score | DOUBLE | Between 0.0 and 100.0 |

Relationships: a track can have **multiple artists** (bridge table
`track_artists` in Phase 7). `track_id` is referenced by `events.track_id`.

---

## 5. events  (the main fact dataset)

| Column | Type | Rule |
|---|---|---|
| event_id | STRING | Primary key. Format: `e_0000001`. Unique, not null |
| session_id | STRING | Format: `s_0000001`. Not null |
| user_id | STRING | Must exist in `users.user_id` |
| track_id | STRING | Must exist in `tracks.track_id` |
| event_type | STRING | One of: `play`, `skip`, `pause`, `resume`, `complete`, `replay` |
| event_timestamp | TIMESTAMP | Between 2024-01-01 and 2025-12-31 |
| ingestion_timestamp | TIMESTAMP | >= event_timestamp (arrives after it happens) |
| device_type | STRING | One of: `mobile`, `desktop`, `tablet`, `smart_speaker`, `tv` |
| listened_seconds | INT | 0 <= value <= track duration (for `complete`, equals duration) |

### Expected intentional defects (injected in Phase 2)

| Defect | Example | How Silver handles it |
|---|---|---|
| missing user_id | user_id = null | quarantine: `missing_user_id` |
| duplicate event_id | same event_id twice | deduplicate, keep first |
| invalid timestamp | year 1999 or year 2099 | quarantine: `invalid_timestamp` |
| negative listening duration | listened_seconds = -5 | quarantine: `negative_duration` |
| unknown track_id | track_id not in tracks | quarantine: `unknown_track_id` |
| invalid event_type | event_type = "download" | quarantine: `invalid_event_type` |

---

## Bridge tables (designed now, built in Phase 7)

| Table | Columns | Purpose |
|---|---|---|
| track_artists | track_id, artist_id | many-to-many tracks ↔ artists |
| artist_genres | artist_id, genre_id | many-to-many artists ↔ genres |

These bridge tables exist because a track can have several artists, and an
artist can span several genres. A single column cannot hold that.