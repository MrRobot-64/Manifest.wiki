# Discord alerts

Manifest can post to a Discord channel when containers newly have an update.

1. In Discord: channel settings → **Integrations** → **Webhooks** → **New Webhook** → **Copy Webhook URL**.
2. In Manifest click the **gear icon**, paste the URL, optionally fill in the Manifest address (so alerts link back here), and press **Save**, then **Send test**.

Settings are stored on the server in the `manifest-data` volume (`/data/settings.json`); the webhook URL is never sent back to the browser (only its last 4 characters are shown). Only real `https://discord.com/api/webhooks/...` URLs are accepted. Alternatively set `DISCORD_WEBHOOK_URL` / `PUBLIC_URL` in `.env` as defaults; anything saved in the dialog overrides them. Only signed-in users can change these settings.

Behavior: one message per refresh, grouped by machine. A container alerts once when it becomes outdated, and again only after it has been updated and a newer image appears. The first refresh after enabling alerts lists everything that is already outdated. Containers that become "unknown" (e.g. rate limited) do not trigger or reset alerts. Alert state is kept in the `manifest-data` volume, so restarts don't resend. If Discord is unreachable, Manifest retries at the next refresh.
