# Changelog — PiTail

Format loosely follows Keep a Changelog 1.1. Moved here from README.md on 2026-12-09.

## Unreleased

- **Password storage:** salted PBKDF2-HMAC-SHA256 (600,000 iterations) replaces unsalted SHA-256. Existing hashes are accepted once and upgraded on successful login. `pitail.conf` is now written atomically with mode `0600`.
- **Forced password change:** logging in with the default `pitail` password blocks everything except Settings until it is changed; `pitail` is rejected as a new password.
- **Fixed:** `templates/settings.html` was missing an `{% endblock %}`, so the Settings page failed to render.

## v2.4 — 2026-06-05

- **E-paper install hardened:** `install_epaper.sh` no longer hard-exits on best-effort steps. The venv uses `--system-site-packages` so the apt-installed lgpio and gpiozero are visible. Added an rpi-lgpio shim and per-module checks, plus `fix_epaper.sh` for existing installs.
- **USB OTG fixed:** the installer sets `dtoverlay=dwc2,dr_mode=peripheral` and strips the stock image's conflicting host-mode lines. Added `fix_usb.sh`.
- **Hotspot rewritten with hostapd + dnsmasq:** NetworkManager's hotspot does not reliably enter AP mode on the Zero 2 W. The watchdog hands `wlan0` between NetworkManager and hostapd cleanly, and the UI's manual start/stop uses the same path. Added `fix_hotspot.sh`.

## v2.2 — 2026-04-18

- Waveshare 2.13" V3 e-paper display with rotating screens and a hotspot QR code.

## v2.1 — 2026-04-05

- Hardware auto-detection; PiSugar install from the UI.

## v2.0

- PiSugar 3 battery integration, off by default.
  - Battery page: gauge, voltage, charge state, auto-shutdown, charge protection, RTC sync, button mapping.
  - Settings gained the hardware toggle; the dashboard gained a battery card.

## v1.0 — 2026-04-05

- Initial release: WiFi management, Tailscale, auto-hotspot, USB OTG.
