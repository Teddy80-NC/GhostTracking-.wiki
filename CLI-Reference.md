# CLI Flag Reference & Automation Guide

In addition to its interactive 11-module menu (`GhostTracking`), **GhostTracking-** supports `argparse` CLI flags for single-command execution and scripting.

---

## Available Flags

| Flag | Argument | Description |
| :--- | :--- | :--- |
| `-h`, `--help` | — | Display CLI help menu and exit |
| `--ip` | `TARGET` | **Option 1:** IP & Domain Geolocation Tracker (includes RFC-1918 private range detection) |
| `--my-ip` | — | **Option 2:** Show Local & Public Network Profile |
| `--phone` | `NUMBER` | **Option 3:** Phone Number Metadata Lookup (e.g., `+972501234567`) |
| `--user` | `QUERY` | **Option 4:** 24-Platform Username & Full-Name OSINT |
| `--wifi` | — | **Option 5:** Nearby Wi-Fi Network Scanner |
| `--bt` | — | **Option 6:** Nearby Bluetooth Device Prober |
| `--lan` | `CIDR` | **Option 7:** Local Network Host Sweep (auto-appends `/24` if omitted) |
| `--nmap` | `TARGET` | **Option 8:** Nmap Service Mapper |
| `--profile` | `1..8` | Nmap scan profile for `--nmap` (`1`=-F, `2`=-sV, `3`=-sT, `4`=-A, `5`=-sC, `6`=-p-, `7`=-sU, `8`=-Pn) |
| `--dns` | `DOMAIN` | **Option 9:** DNS & DMARC Dig Reconnaissance (supports reverse IP PTR) |
| `--web` | `URL` | **Option 10:** Web Infrastructure & Security Header Audit |
| `-y`, `--yes` | — | Auto-confirm authorization prompt for active network scans |

---

## Examples

```bash
# Passive OSINT & DNS lookups
GhostTracking --ip 8.8.8.8
GhostTracking --user pal
GhostTracking --phone +972501234567
GhostTracking --dns example.com

# Authorized active network & web scans
GhostTracking --lan 192.168.1.0/24 --yes
GhostTracking --nmap 192.168.1.1 --profile 2 --yes
GhostTracking --web https://example.com --yes
```
