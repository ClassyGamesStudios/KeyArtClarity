# CapsuleHotOrNot

A Flask app with two sides:

- **Developer portal** — add a game profile by Steam App ID; the app pulls the
  game's tags (with their Steam tag ids) and main capsule image straight from
  Steam's store page, computes a lion's-share weight per tag, and lets a
  developer upload media assets per category (with dimension validation).
- **Player portal** — sign in with Steam (OpenID), pull the player's owned games
  and playtime, total playtime per tag (all-time, last 2 weeks, and a recency
  "multiplier" view), and match the player to genre clusters.

Every game gets a 448-dimension **binary tag vector**. Games are clustered
(K-means, cosine, auto-k by silhouette) into named genre categories, visualised
with a t-SNE scatter (`/dev/vectors`). Each player is matched to their best-fit
categories by cosine similarity to the cluster centroids.

## Data source note

SteamDB forbids scraping, so all data is pulled from Steam directly: tags from
the store page's `InitAppTagModal` payload (ids match SteamDB's `/tag/<id>/`),
the `capsule_616x353.jpg` asset for the capsule, and the Steam Web API
(`GetOwnedGames`, `GetRecentlyPlayedGames`, `GetPlayerSummaries`).

## Setup

1. Python deps:
   ```
   pip install -r requirements.txt
   ```
2. Postgres 16 running locally. The easiest way is Docker:
   ```
   docker run -d --name kac-pg -e POSTGRES_PASSWORD=postgres \
     -p 127.0.0.1:5432:5432 -v kac-pg-data:/var/lib/postgresql/data postgres:16
   docker exec kac-pg createdb -U postgres game_profiles_db
   ```
   Connection defaults to `postgres`/`postgres` on `127.0.0.1:5432`; override
   with `PG_HOST` / `PG_PORT` / `PG_DB` / `PG_USER` / `PG_PASSWORD` env vars
   (or a `.env` file). For real data, restore a `pg_dump` of the server's
   database into it (see `deploy/README.md`).
3. Steam Web API key — set the `STEAM_API_KEY` env var, or create a
   `secrets_local.py` (gitignored) with:
   ```python
   STEAM_API_KEY = 'your_key_here'
   ```
4. Seed the tags table (from `tags_data.py`) and run:
   ```
   python db.py       # create tables, seed tags + image categories
   python app.py      # http://127.0.0.1:5000
   ```

## Layout

- `app.py` — routes, Steam scraping/lookup, vectors, clustering, player matching
- `db.py` — Postgres schema and all queries
- `tags_data.py` — the ~448 Steam tag reference dataset (seeds the `tags` table)
- `templates/` — Jinja templates
- `bulk_populate.py` — one-off: bulk-load an account's owned games + vectors

## Database (`game_profiles_db`)

`developer_profile`, `game_profile`, `tags`, `players_profile`,
`image_categories`, `media`, plus voting-scaffold tables
(`media_score_log`, `matchups`, `matchup_log`).
