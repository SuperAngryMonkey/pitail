# DESIGN — PiTail

## Goal

Manage a headless Pi Zero 2 W's networking (WiFi and Tailscale), and optionally its battery, from a browser. Never needs a keyboard, monitor or terminal after install.

## Constraints

- Hardware: Pi Zero 2 W (brcmfmac WiFi chip) running Raspberry Pi OS Lite (Bookworm).
- There must always be a way in: no WiFi, the wrong WiFi, or a broken Tailscale must not lock the user out.

## Architecture

- **`app.py`:** a single Flask app holding all routes and the backend calls (`nmcli`, `tailscale`, PiSugar). It runs as `pitail.service`.
- **`pitail-wifi-watch.service`:** a watchdog. If there is no client connection after about 2 minutes, it hands `wlan0` from NetworkManager to hostapd + dnsmasq and brings up the hotspot. Once WiFi is configured, it hands it back.
- **USB OTG:** `dtoverlay=dwc2,dr_mode=peripheral` with `g_ether`. The Pi shows up as a USB Ethernet adapter at 192.168.7.2.
- **`display.py`:** the optional e-paper status screens.
- **`pitail.conf`:** auto-generated settings and credentials.

## Three ways in

| Path | Address |
|---|---|
| WiFi or tailnet | `http://<pi-ip>:5000` or `pitail.local:5000` |
| USB cable | `http://192.168.7.2:5000` |
| Hotspot | `http://192.168.50.1:5000` |

## Decisions

- **hostapd instead of the NetworkManager hotspot.** NetworkManager does not reliably enter AP mode on the Zero 2 W's brcmfmac chip; hostapd talks to the driver directly (v2.4).
- **Strip the stock image's host-mode USB lines.** They were the real reason gadget mode wouldn't enumerate (v2.4).
- **A venv with `--system-site-packages`.** It lets the apt-installed lgpio and gpiozero be seen by the e-paper code (v2.4).
- **PiSugar off by default**, to keep the app light for people without the hardware.

## Intentionally not included

- HTTPS on the UI. It is meant for the LAN, USB, hotspot or tailnet.
- Multi-user accounts: there is a single admin login.
