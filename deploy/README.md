# Deploying Key Art Clarity (CapsuleHotOrNot)

One Ubuntu box runs everything: gunicorn (the Flask app), Postgres 16, and Caddy
(TLS + static files). Uploaded and Steam-pulled images live on local disk under
`static/uploads`.

## The production server

| What | Where |
|---|---|
| App checkout | `/srv/capsulehotornot`, owned by the `chon` user |
| Settings | `/srv/capsulehotornot/.env` (see `env.example`; never commit it) |
| App service | `capsulehotornot` (systemd, unit in `capsulehotornot.service`) |
| Database | Postgres 16, database `game_profiles_db`, app user `capsule_app` |
| Web server | Caddy, `/etc/caddy/Caddyfile` (keyartclarity.com; certificate files in `/etc/caddy`) |

### Ship a new version

```bash
ssh root@<server>
cd /srv/capsulehotornot
sudo -u chon git pull
sudo -u chon ./.venv/bin/pip install -q -r requirements.txt   # only if requirements changed
systemctl restart capsulehotornot
journalctl -u capsulehotornot -n 50 --no-pager                 # check it booted cleanly
```

On boot the app runs `db.init_db()`, which only creates missing tables and
indexes, so restarting is always safe.

On a new server, `./.venv/bin/python collect_capsules.py` (as `chon`) downloads
any Steam capsule the database lists but the disk lacks (about 370 MB).

### Backups

A systemd timer (`kac-backup.timer`, 04:00 UTC) dumps the database nightly into
`/var/backups/kac/kac-YYYY-MM-DD.dump` and deletes dumps older than 14 days.
The server has no cron, hence the timer. Check it with
`systemctl list-timers kac-backup.timer`; run one now with
`systemctl start kac-backup.service`.

Restore one with `pg_restore --clean --no-owner --role=capsule_app -d game_profiles_db <file>`
(run as the `postgres` user). The dumps live on the same disk as the database,
so copy one off the server now and then (e.g. `scp root@<server>:/var/backups/kac/<file> .`).

## Working locally against a copy of the live data

```bash
# 1. Local Postgres (once)
docker run -d --name kac-pg -e POSTGRES_PASSWORD=postgres \
  -p 127.0.0.1:5432:5432 -v kac-pg-data:/var/lib/postgresql/data postgres:16

# 2. Copy the live database down and load it
ssh root@<server> 'cd /tmp && su postgres -c "pg_dump -Fc --no-owner --no-privileges game_profiles_db"' > prod.dump
docker exec kac-pg dropdb -U postgres --if-exists game_profiles_db
docker exec kac-pg createdb -U postgres game_profiles_db
docker exec -i kac-pg pg_restore -U postgres -d game_profiles_db --no-owner < prod.dump

# 3. Test and run
./.venv/bin/python selftest.py    # builds and drops its own scratch database
./.venv/bin/python app.py         # http://127.0.0.1:5000
```

With no `.env`, the app connects to `postgres`/`postgres` on `127.0.0.1:5432`,
which is what the container above provides. `CHON_ENV` defaults to development
locally, which enables `/player/test-login/<steam_id>`.

## A new server from scratch

`bash deploy/setup-ubuntu.sh` installs Postgres, Python and Caddy, creates the
database and its user, writes `.env` and creates the tables. Then:

1. Put `STEAM_API_KEY` in `.env` and set `CHON_ENV=production`. In production the
   app refuses to boot with a default `SECRET_KEY`/`ADMIN_PASSWORD` or without a
   Steam key, and the test-login backdoor 404s.
2. Restore a backup (above) to bring the data across.
3. Install the systemd unit (`capsulehotornot.service`) and the Caddyfile.
4. Firewall: 80/443 and SSH only. Postgres listens on localhost only by default;
   keep it that way.
5. Steam OpenID only works over the public HTTPS domain, so log in via the
   domain, not the IP.

## Scraping from the server

Steam rate-limits datacenter IPs harder than residential ones, and this project
has been blocked before. Either run `ingest_upcoming.py` / `collect_capsules.py`
from your own machine against the server's database, or run them on the box
gently (concurrency <= 5-8, off-peak) and expect the occasional 15-60 minute
cooldown.

## After adding games

Clustering is cached in `vectors_cache.json` and new games are invisible to
genre matching until it is rebuilt. `/dev/vectors` shows a staleness warning;
hit `/dev/vectors?refresh=1` (minutes) or run:

```bash
./.venv/bin/python -c "import app; app.save_cluster_cache(app.compute_vector_scatter())"
```
