# auth

Configuration files for [authentik](https://goauthentik.io/), a self-hosted identity provider, deployed via Docker Compose and exposed through Tailscale.

## Stack

[compose.yml](compose.yml) defines four services:

- **postgresql** — PostgreSQL 16 (Alpine) backing store for authentik. Data persists in the `database` volume.
- **authentik-ts** — Tailscale sidecar (userspace mode) that joins the tailnet and serves HTTPS on `443`, reverse-proxying to the authentik server on `127.0.0.1:9000`. Funnel is disabled, so the service is reachable only from inside the tailnet.
- **server** — authentik web/API server. Shares its network namespace with `authentik-ts` (`network_mode: service:authentik-ts`) so Tailscale fronts it directly.
- **worker** — authentik background worker. Mounts the host Docker socket to manage outposts and runs as root so it can write to the shared `authentik-certs` / `authentik-templates` volumes.

## Configuration

Runtime values are loaded from a `.env` file (gitignored). Required variables:

| Variable | Purpose |
| --- | --- |
| `PG_PASS` | PostgreSQL password (required) |
| `PG_USER` | PostgreSQL user (default: `authentik`) |
| `PG_DB` | PostgreSQL database name (default: `authentik`) |
| `AUTHENTIK_SECRET_KEY` | authentik secret key (required) |
| `AUTHENTIK_IMAGE` | authentik image (default: `ghcr.io/goauthentik/server`) |
| `AUTHENTIK_TAG` | authentik version tag (default: `2026.2.2`) |
| `TS_AUTHKEY` | Tailscale auth key (required) |
| `TS_EXTRA_ARGS` | Extra args passed to `tailscaled` |

The inline `authentik-ts-serve` config block is rendered into `/config/serve.json` inside the Tailscale container and controls the HTTPS front end.

## Usage

```sh
docker compose up -d
```

Once running, authentik is reachable at `https://authentik-ts.<tailnet>.ts.net` from any device on the tailnet.
