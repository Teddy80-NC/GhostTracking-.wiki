# Welcome to the GhostTracking- Wiki!

**GhostTracking-** is a cross-platform OSINT & Network Reconnaissance Suite (*Code by Taidor Lam | Original Framework by HunxByts*), featuring pre-built standalone binaries for **Linux (`x86_64`)**, **Windows (`x86_64.exe`)**, and **macOS (`arm64`)**.

---

## Current Project Status (`v2.2.0`)
* **Release State:** Stable (`v2.2.0`) with automated GitHub Actions CI/CD builds and SHA-256 verification checksums.
* **Execution Modes:** Supports both an interactive 11-module TUI menu and non-interactive CLI flags (`--help`, `--ip`, `--user`, `--nmap`, `--dns`, `--web`, etc.).
* **Reporting Engine:** Generates dark-mode `.html` dossiers, `.json` exports, PowerShell `.ps1` scripts, and merged Master `.pdf` reports (`Option 11 -> A`).

---

## Integrated Modules (11-Module Suite)
1. **IP & Domain Tracker (`--ip`)**: Public geolocation, ASN/ISP telemetry, reverse PTR lookup, and automatic RFC-1918 private/lab subnet profiling.
2. **Local & Public Network Profile (`--my-ip`)**: Displays active interfaces, local IPv4/IPv6 addresses, and external gateway telemetry.
3. **Phone Number Metadata Lookup (`--phone`)**: Carrier, region, timezone, and E.164 validation via `phonenumbers`.
4. **24-Platform Username & Full-Name OSINT (`--user`)**: Concurrent account discovery and public profile correlation across 24 platforms.
5. **Nearby Wi-Fi Network Scanner (`--wifi`)**: Access point SSID, BSSID, channel, and signal strength enumeration via `nmcli`.
6. **Nearby Bluetooth Device Prober (`--bt`)**: Active BLE/Classic device discovery via `bluetoothctl`.
7. **Local Network Host Sweep (`--lan`)**: ARP/ping host discovery with automatic `/24` CIDR normalization and MAC vendor identification.
8. **Nmap Subnet & Service Mapper (`--nmap`)**: 8 built-in audit profiles (`-F`, `-sV`, `-sT`, `-A`, `-sC`, `-p-`, `-sU`, `-Pn`) plus Custom Nmap Flags (`[9]`).
9. **DNS & DMARC Dig Reconnaissance (`--dns`)**: Queries `A`, `AAAA`, `MX`, `NS`, `TXT`, `CNAME`, `SOA`, `_dmarc`, and reverse IP `PTR` records with IPv4 fallback.
10. **Web Infrastructure & Header Auditor (`--web`)**: Fingerprints HTTP server headers and audits HSTS, CSP, X-Frame-Options, Referrer-Policy, and Permissions-Policy.
11. **Live Report Trail Log Monitor**: Browse saved reports, open in browser, view in terminal, export individual PDFs, or merge all scans into one Master PDF (`[A]`).

---

## Quick CLI Usage
```bash
# Launch interactive menu
GhostTracking

# Run single-command scans
GhostTracking --help
GhostTracking --ip 8.8.8.8
GhostTracking --user pal
GhostTracking --nmap 192.168.1.1 --profile 2 --yes
```

---

## Roadmap
* **v2.3.0**: Subdomain enumeration module (Certificate Transparency / `crt.sh` integration) and WHOIS registrar lookup.
* **v2.4.0**: Exportable CSV/Markdown report formats alongside HTML, JSON, PS1, and PDF.
* **v2.5.0**: Configuration file support (`~/.ghosttracking.json`) for custom API keys and default scan profiles.

---

## Legal & Authorization Notice
Active network scanning modules (`--lan`, `--nmap`, `--web`) must only be executed against networks, hosts, and domains you own or have explicit written authorization to test.
