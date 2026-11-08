# Dashboard widget (Homepage)

`GET /api/stats` returns only the counts (`total`, `outdated`, `up_to_date`, `unknown`, `offline_environments`, `refreshing`, `last_refresh`) for dashboards that can't sign in. It needs an API key in an `X-API-Key` header (or `Authorization: Bearer ...`); wrong keys are rate-limited and a key is never accepted in the URL. It stays off (404) until at least one key exists.

**Create a key in the app:** gear icon → **API keys** → name it (e.g. "Homepage") → **Create API key**, and copy it right away (only a hash is stored, so it can't be shown again). Each key belongs to the user who created it: it stops working if that user is deleted, an admin presses **Revoke keys** for them, or an admin resets their password. Users can revoke their own keys any time; up to 5 per user. A key can read the counts and nothing else, whatever role its owner has.

*Optional:* a single global key via `STATS_API_KEY` in `.env` (`openssl rand -hex 24`) also works, for setups with the login disabled.

Homepage `services.yaml`:

```yaml
- Manifest:
    icon: http://<manifest-host>:8080/static/logo.svg
    href: http://<manifest-host>:8080/
    description: Container update status
    siteMonitor: http://<manifest-host>:8080
    widget:
      type: customapi
      url: http://<manifest-host>:8080/api/stats
      refreshInterval: 60000
      headers:
        X-API-Key: "{{HOMEPAGE_VAR_MANIFEST_KEY}}"   # or paste the key; env var keeps it out of git
      mappings:
        - { field: outdated,   label: Outdated,   format: number }
        - { field: up_to_date, label: Up to date, format: number }
        - { field: unknown,    label: Unknown,    format: number }
        - { field: total,      label: Containers, format: number }
```

If you use the `{{HOMEPAGE_VAR_...}}` form, add `HOMEPAGE_VAR_MANIFEST_KEY=<the same key>` to the Homepage container's environment.
