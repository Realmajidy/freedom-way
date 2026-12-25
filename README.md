<div align="center">

<img src="assets/hero.png" alt="Freedom Way" width="100%" />

<br />

<p>
  <strong>English</strong> &nbsp;·&nbsp; <a href="README.fa.md"><strong>فارسی</strong></a>
</p>

<p>
  Find working connections on Windows, switch between System Proxy and TUN, and keep your own configs private.
</p>

<p>
  <a href="https://github.com/Realmajidy/freedom-way/releases/latest"><strong>Download v1.8.0</strong></a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Changelog</a> &nbsp;·&nbsp;
  <a href="SECURITY.md">Security</a> &nbsp;·&nbsp;
  <a href="https://github.com/Realmajidy/freedom-way/issues">Report an Issue</a>
</p>

</div>

---

## Download — v1.8.0

Self-contained builds for **Windows 10 / 11 (64-bit)**. Nothing extra to install.

| Edition | File | Size | Notes | Download |
| --- | --- | ---: | --- | :---: |
| **Full** | `FreedomWay-1.8.0-win-x64.zip` | 100.10 MB | Normal desktop use (data stored in your user profile) | [Download](https://github.com/Realmajidy/freedom-way/releases/download/v1.8.0/FreedomWay-1.8.0-win-x64.zip) |
| **Portable** | `FreedomWay-1.8.0-portable-win-x64.zip` | 100.10 MB | Keeps all data inside its `data\` folder (good for USB) | [Download](https://github.com/Realmajidy/freedom-way/releases/download/v1.8.0/FreedomWay-1.8.0-portable-win-x64.zip) |
| **Checksums** | `SHA256SUMS.txt` | < 1 KB | File hashes for verification | [View](https://github.com/Realmajidy/freedom-way/releases/download/v1.8.0/SHA256SUMS.txt) |

All versions are listed on the [Releases page](https://github.com/Realmajidy/freedom-way/releases). Always run `FreedomWay.exe` from the extracted root folder.

---

## What It Does

- **Finds working servers:** Tests real HTTPS reachability before connecting, scores by measured latency and speed, and spreads checks across distinct subnets.
- **Auto-failover pool (`urltest`):** Combine 2–5 verified servers into one pool that switches automatically if a route drops, and keeps working across TUN and elevation changes.
- **OpenVPN & multi-protocol support:** Built-in VPNGate OpenVPN mirror sync with handshake pre-filter, plus VLESS, Reality, VMess, Trojan, Shadowsocks, Hysteria2, TUIC, WireGuard, SOCKS, and HTTP/S (via `sing-box`).
- **System Proxy & TUN:** Switch between `Clear Proxy`, `System Proxy`, and `TUN`. Automatic `mixed → gvisor → system` stack fallback keeps TUN reliable on different Windows setups.
- **In-tunnel DNS failover:** Automatically falls back from primary DoH to a secondary IP-literal DoH resolver inside the tunnel, with optional direct DNS suffix bypass.
- **Network tools & data usage:** Outbound UDP test, Clean Anycast CDN IP scanner, WARP endpoint/MTU tuner, per-ISP protocol learning, and per-app VPN vs. direct traffic usage.
- **Exit country globe:** Shows your active exit country and connection path on an offline interactive globe with smooth cached rendering.
- **Private personal configs:** Import via `Ctrl+V`, file, or QR code. Configs stay local in your database and are never uploaded or shared.
- **Country failover & diagnostics:** Lock automatic switching to one country or a priority order, run the troubleshooter, or export a redacted diagnostic report.

---

## Quick Start

1. Download the **Full** or **Portable** zip above.
2. Extract it to a folder where you have write access.
3. Open `FreedomWay.exe`.
   - **System Proxy** runs without Administrator rights.
   - **TUN** asks for Administrator permission once and keeps your current connection or pool.

---

## Verify Integrity (SHA-256)

```powershell
Get-FileHash -Algorithm SHA256 .\FreedomWay-1.8.0-win-x64.zip
Get-FileHash -Algorithm SHA256 .\FreedomWay-1.8.0-portable-win-x64.zip
```

| File | SHA-256 |
| --- | --- |
| `FreedomWay-1.8.0-win-x64.zip` | `2EDCFB6DAA38136222C5A6C8FB47B81873FC531BB8A60393DC53F345DF30986B` |
| `FreedomWay-1.8.0-portable-win-x64.zip` | `2EBCBA3B1003F353AEAA36510864E3F9F7CD4EDA789630795FA3AEE4EE4F0C85` |
| `FreedomWay.exe` | `0D145C6355809D31B0E1DF295F3FF0E9ED18C49C8F5D4DF56F168ABD4BBAA161` |
| `FreedomWay.Helper.exe` | `F4CA3B7AD96ED2CC9D458A6D1323161BC860B0600C82533615BB50498607D467` |
| `waypoint_core.dll` | `C8B25B4E0E247162E1FA17818B7C8E7940AEA459507DA60A23D9C8D14D297400` |
| `engines/sing-box/sing-box.exe` | `3B05BED4DCBFCAF2CEA3DE786486D8BCC0354582B104A31DB67C3A7C27FF9B2C` |
| `engines/wintun/wintun.dll` | `E5DA8447DC2C320EDC0FC52FA01885C103DE8C118481F683643CACC3220DAFCE` |

---

## Notes

- **Build tag:** GitHub release `v1.8.0` packages internal build `2.3.2`.
- **Closed-source:** Free to download and use from official Releases; source code is not public. See [LICENSE](LICENSE).
- **Unsigned build:** Windows SmartScreen may show a warning on first launch. Verify the `SHA-256` hash above before running.
- **Public servers:** Operators of free/public servers can see connection metadata and unencrypted traffic. Use your own trusted configs for sensitive work.
- **Third-party components:** Includes unmodified `sing-box v1.14.9` (`GPL-3.0-or-later`) and `Wintun 0.14.1`. Details in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).