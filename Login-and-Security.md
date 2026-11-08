# Login and public access

Everything (page, API, settings, Update button) requires signing in.

**First sign-in:** username `admin`, password `manifest`. You are immediately forced to choose a new password (at least 10 characters) before you can see anything else. Afterwards, click the gear icon to change your password, create users, reset or delete users.

- **Roles:** *Administrators* can do everything: update containers, change settings (Discord) and manage users. *Standard users* are read-only: they can see the table and press Refresh, but the server refuses Update, settings and user management for them. An admin picks the role when creating a user and can switch it later with **Make admin** / **Make standard** in the Users list (you can't change your own role, so there is always an administrator). Users created by an admin must choose their own password at first sign-in, as do users whose password an admin resets.
- **Default login is LAN-only:** until the password has been changed, `admin/manifest` is refused from addresses outside your local network (private, loopback, Tailscale/CGNAT ranges). This stops a stranger who finds a freshly deployed public instance from claiming it. It relies on Manifest seeing the real visitor address: behind a reverse proxy you **must** set `TRUST_PROXY=true`. (`BOOTSTRAP_ANYWHERE=true` removes the restriction; don't.)
- **Lost the admin password?** Delete the users file and restart; the default login comes back (LAN only): `sudo docker compose exec manifest rm /data/users.json && sudo docker compose restart`. This deletes all users.
- Accounts live in `/data/users.json` in the `manifest-data` volume (passwords as scrypt hashes).

### Two-factor authentication (2FA)

Every user can turn on 2FA from the gear icon → **Two-factor authentication**: confirm your password, scan the QR code with an authenticator app (Google Authenticator, Authy, 1Password, Bitwarden...), enter the first 6-digit code, and save the **8 one-time recovery codes** (shown only once). From then on, signing in asks for the password and then a code.

- Standard TOTP (RFC 6238); a code can be used only once, and guessing is rate-limited per address and per user.
- A recovery code works in place of an app code and is used up. Turning 2FA off needs your password **and** a current code or recovery code.
- Lost the phone and the recovery codes? An administrator can use **Reset 2FA** next to the user in the Users list. If the only admin is locked out, delete `/data/users.json` (see above).
- The TOTP secret is stored in `users.json` so codes can be checked; protect the data volume and its backups like a password file.
- Users cannot enable 2FA while a forced password change is pending (they finish that first).

| Variable | Default | Meaning |
|---|---|---|
| `SESSION_HOURS` | `168` | How long a login lasts |
| `TRUST_PROXY` | `false` | `true` behind a reverse proxy, so the real visitor address is used for login limits and the default-login restriction |
| `BOOTSTRAP_ANYWHERE` | `false` | Allow the default login from any address |
| `MANIFEST_SECRET_KEY` | auto | Session signing key; auto-generated and kept in the data volume |
| `AUTH_DISABLED` | `false` | `true` turns the login off entirely (LAN only!) |

Details: sessions are a signed, HttpOnly, SameSite=Strict cookie (Secure over HTTPS); 5 failed logins from one address block it for 15 minutes; changing or resetting a password signs that user out everywhere; cross-origin POSTs are rejected; security headers are sent.

### Before you put this on the internet

- **Change the default password first**, from your LAN, before exposing anything.
- **Use HTTPS.** Never publish plain `http://host:8080`: passwords would travel in clear text. Put Manifest behind a reverse proxy with a certificate (e.g. Nginx Proxy Manager + Let's Encrypt, or a Cloudflare Tunnel), publish only the proxy, set `TRUST_PROXY=true`, and don't port-forward 8080 directly. Make the proxy pass the `Host` header unchanged.
- **Consider whether it needs to be public at all.** A VPN (WireGuard/Tailscale) or Cloudflare Access in front of it is much safer than a password alone. This app holds a Portainer API token and can recreate containers.
- **Limit the damage:** use long unique passwords, create the Portainer token from a dedicated user with only the access it needs, give most people the Standard role, and set `ENABLE_UPDATES=false` if you don't need the Update button remotely.
- The page shows your container and image names to anyone who signs in.
