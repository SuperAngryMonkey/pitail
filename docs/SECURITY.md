# SECURITY — PiTail

## Default credentials: change them

| What | Default |
|---|---|
| Web login | `admin` / `pitail` |
| Hotspot `PiTail-Setup` | `pitail123` |

Both are the same on every install, so anyone who has read the README knows them.
- The web login is forced to change on first login: until the default password is replaced, every page except Settings is blocked.
- Change the hotspot password under Settings → hotspot.

Until both are changed, anyone in WiFi range during hotspot mode can join the hotspot and log in.

## Secrets and where they live

- **Web credentials:** in `pitail.conf` on the Pi (auto-generated, mode `0600`, not in git). The password is stored as salted PBKDF2-HMAC-SHA256 (600,000 iterations); older unsalted SHA-256 hashes are accepted once and upgraded on login.
- **Tailscale auth key:** pasted into the UI and stored by `tailscaled`, not by PiTail.

## Network exposure

The UI listens on :5000 over plain HTTP on every interface: WiFi, tailnet, USB gadget and the hotspot. That is deliberate, so there is always a way in. It also means:
- the login is the only barrier on the LAN and hotspot;
- on the tailnet, ACLs should limit who can reach port 5000.

The UI can join networks, change Tailscale routes and shut the Pi down, so treat the login as an admin credential.

## If credentials leak

1. Change the web login in Settings.
2. Change the hotspot password.
3. If Tailscale settings may have been changed, check the advertised routes and the device in the Tailscale admin console.
