# Configuration

| Variable | Default | Meaning |
|---|---|---|
| `PORTAINER_URL` | required | e.g. `https://portainer.lan:9443` |
| `PORTAINER_API_TOKEN` | required | Sent as `X-API-Key` |
| `PORTAINER_SKIP_TLS_VERIFY` | `false` | `true` for self-signed certs |
| `REFRESH_INTERVAL_HOURS` | `6` | Background refresh interval (fractions allowed) |
| `PORTAINER_STATUS_PATH` | auto | Override Portainer image-status route, e.g. `/api/docker/{eid}/containers/{cid}/image_status` |
| `CONCURRENCY` | `8` | Parallel container checks |
| `ENABLE_UPDATES` | `true` | Show the **Update** button. Set `false` for a read-only dashboard |

Login, session and proxy variables (`SESSION_HOURS`, `TRUST_PROXY`, `BOOTSTRAP_ANYWHERE`, `MANIFEST_SECRET_KEY`, `AUTH_DISABLED`) are listed on [Login and Security](Login-and-Security). Discord variables are on [Discord Alerts](Discord-Alerts), and `STATS_API_KEY` is on [Homepage Widget](Homepage-Widget).
