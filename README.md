# Unraid Community Applications templates

Unraid Docker templates maintained by Zaky.

| App | Image | Upstream |
|---|---|---|
| Cliparr | `ghcr.io/techsquidtv/cliparr:latest` | https://github.com/TechSquidTV/Cliparr |

## Cliparr notes

- **APP_KEY** is required (32+ characters). Generate with `openssl rand -hex 32` and never change it afterwards, or you will need to reconnect Plex/Jellyfin.
- **HTTPS is required for the editor.** Browsers only expose WebCodecs and `crypto.randomUUID` in a secure context, so `http://<server-ip>:7171` loads but fails with `crypto.randomUUID is not a function`. Enable *Use Tailscale* (Serve) on the container, or put it behind a reverse proxy with TLS.
- The template runs the container as `99:100` (`nobody:users`) so `/mnt/user/appdata/cliparr` stays compatible with Unraid's permission tools.
- Cliparr has no user accounts. Do not expose it publicly without an auth proxy or VPN.

## Manual install

Copy `templates/cliparr.xml` to `/boot/config/plugins/dockerMan/templates-user/my-cliparr.xml`, then choose it in **Docker → Add Container → Template**.

## Support

- Application bugs: https://github.com/TechSquidTV/Cliparr/issues
- Template issues: open an issue on this repository.

Licensed under MIT (templates and docs only; the Cliparr image has its own license).
