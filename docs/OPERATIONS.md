# OPERATIONS — PiTail

## Install

```bash
git clone https://github.com/SuperAngryMonkey/pitail.git
cd pitail
sudo bash install.sh
sudo reboot        # required for USB OTG
```

Optional extras: `scripts/install_pisugar.sh` and `scripts/install_epaper.sh`.

## Services

```bash
sudo systemctl status pitail
sudo journalctl -u pitail -f
sudo systemctl status pitail-wifi-watch
sudo journalctl -u pitail-wifi-watch -f
```

## Repair scripts (bring an older install to v2.4)

| Script | Fixes |
|---|---|
| `fix_hotspot.sh` | Moves the hotspot to hostapd + dnsmasq. |
| `fix_usb.sh` | Fixes USB OTG peripheral mode. |
| `fix_epaper.sh` | Fixes the e-paper venv and dependencies. |

## Troubleshooting

- **The hotspot never appears:** check `pitail-wifi-watch` logs. Wait the full 2 minutes after boot.
- **USB shows nothing on Windows:** install the RNDIS driver (link in README). macOS and Linux need nothing.
- **PiSugar page empty:** I2C must be enabled (`raspi-config` → Interface Options → I2C).
- **Tailscale won't connect:** paste a fresh auth key under Tailscale → Auth Key.
