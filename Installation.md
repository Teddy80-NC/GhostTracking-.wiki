# Installation & Cross-Platform Setup

**GhostTracking-** (`v2.2.0`) runs either as a zero-dependency standalone executable or directly from Python source on **Linux**, **Windows**, and **macOS**.

---

## 1. Pre-Built Standalone Binaries (Recommended)
Download the latest executable and `.sha256` checksum from **GitHub Releases → `v2.2.0`**:
* **Linux (`x86_64`)**: `GhostTR-linux-x86_64`
* **Windows (`x86_64`)**: `GhostTR-windows-x86_64.exe`
* **macOS (`arm64`)**: `GhostTR-macos-arm64`

### Global Linux Install (Kali / Parrot OS / Ubuntu)
```bash
chmod +x GhostTR-linux-x86_64
sudo mv GhostTR-linux-x86_64 /usr/local/bin/GhostTracking
GhostTracking --help
```

### Verify Checksum (Optional)
```bash
sha256sum -c GhostTR-linux-x86_64.sha256
```

---

## 2. Run from Source (Python 3.10+)
```bash
git clone https://github.com/Teddy80-NC/GhostTracking-
cd GhostTracking-
python3 -m venv venv
./venv/bin/pip install -r requirements.txt
./venv/bin/python3 GhostTR.py
```

### Optional System Tools (Linux)
For full hardware and active recon capabilities, ensure these standard utilities are installed:
* `nmap` (Option 7 LAN sweep & Option 8 Nmap service mapper)
* `dnsutils` / `dig` (Option 9 DNS & DMARC reconnaissance)
* `network-manager` / `nmcli` (Option 5 Wi-Fi scanner)
* `bluez` / `bluetoothctl` (Option 6 Bluetooth device prober)
