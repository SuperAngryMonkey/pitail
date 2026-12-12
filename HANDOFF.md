# HANDOFF — PiTail

**State as of 2026-12-09.** v2.4 (2026-06-05) is current. It is stable, with no work since June apart from the license file.

## What works

- Flask web UI on :5000 covering WiFi (nmcli), Tailscale (install, auth, routes, peers) and settings.
- A hostapd + dnsmasq auto-hotspot, `PiTail-Setup`, which starts about 2 minutes after boot if there is no WiFi.
- USB OTG Ethernet gadget at 192.168.7.2 (`dwc2` in peripheral mode).
- Optional PiSugar 3 battery page, off by default.
- Optional Waveshare 2.13" V3 e-paper status display with rotating screens and a hotspot QR code.
- `fix_*.sh` scripts that bring older installs up to v2.4 without a reinstall.

## Open

- The default web password (`pitail`) is now forced to change on first login. The default hotspot password (`pitail123`) is still a fixed value in the installer, and changing it is up to the user; see `docs/SECURITY.md`.
- Nothing else is in progress.

## Where to look

- `README.md` for features, install and access methods.
- `docs/DESIGN.md`, `docs/OPERATIONS.md` and `docs/SECURITY.md`.
