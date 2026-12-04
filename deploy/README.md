# Production deploy (one VM, Mumbai)

Everything runs with `docker compose` (host networking) on one VM in Mumbai: the API and its PostgreSQL side by side, so a query costs ~0 ms. A call invite makes several sequential queries, and the database has to be next to the API: a Singapore↔France split cost ~4 s per ring, and Neon has no Mumbai region (Singapore measured ~65 ms per round trip from this VM). TLS comes from the Caddy already on the box.

| | |
|---|---|
| API | `https://api.147-93-168-181.sslip.io` (`/health`) |
| Postgres | `db` service, `postgres:18-alpine`, listens on 127.0.0.1 only, data in the `landconnect_pgdata` volume |
| LiveKit | **LiveKit Cloud** (`LIVEKIT_*` in `.env.api`; free Build plan). The self-hosted server in this compose file is an opt-in fallback profile |
| Secrets | `/srv/landconnect/deploy/.env.api`, `.env.db` (`.env.livekit` for the fallback); on the VM only, mode 600 |

Redeploy from your machine:

```bash
rsync -az --delete --exclude .pnpm-store --exclude node_modules --exclude .git --exclude '.env*' \
  --include apps/mobile/package.json --exclude 'apps/mobile/*' ./ root@147.93.168.181:/srv/landconnect/
ssh root@147.93.168.181 'cd /srv/landconnect/deploy && docker compose -p landconnect up -d --build'
```

Migrations run inside the API container: `docker compose -p landconnect exec api node src/db/migrate.ts`.
Backup: `docker compose -p landconnect exec -T db pg_dump -U lc -Fc landconnect > lc-$(date +%F).dump`.

Firewall (ufw): only 22/80/443 are public; Caddy's Docker network (172.18.0.0/16) can reach port 4000. The LiveKit UDP/TCP ports are closed while calls run on LiveKit Cloud.

Why Cloud for media: LiveKit Cloud connects each phone to its nearest edge, and group meetings need no SFU capacity on this VM. (On the earlier France VM, self-hosted media went India → France → India and logged repeated "channel congestion"; Cloud measured ~77 ms vs ~190 ms connect time from India.)
