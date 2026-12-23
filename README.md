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
  <a href="https://github.com/Realmajidy/freedom-way/releases/latest"><strong>Download v1.7.0</strong></a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Changelog</a> &nbsp;·&nbsp;
  <a href="SECURITY.md">Security</a> &nbsp;·&nbsp;
  <a href="https://github.com/Realmajidy/freedom-way/issues">Report an Issue</a>
</p>

</div>

---

## Download — v1.7.0

Self-contained builds for **Windows 10 / 11 (64-bit)**. Nothing extra to install.

| Edition | File | Size | Notes | Download |
| --- | --- | ---: | --- | :---: |
| **Full** | `FreedomWay-1.7.0-win-x64.zip` | 99.28 MB | Normal desktop use (data stored in your user profile) | [Download](https://github.com/Realmajidy/freedom-way/releases/download/v1.7.0/FreedomWay-1.7.0-win-x64.zip) |
| **Portable** | `FreedomWay-1.7.0-portable-win-x64.zip` | 99.29 MB | Keeps all data inside its `data\` folder (good for USB) | [Download](https://github.com/Realmajidy/freedom-way/releases/download/v1.7.0/FreedomWay-1.7.0-portable-win-x64.zip) |
| **Checksums** | `SHA256SUMS.txt` | < 1 KB | File hashes for verification | [View](https://github.com/Realmajidy/freedom-way/releases/download/v1.7.0/SHA256SUMS.txt) |

All versions are listed on the [Releases page](https://github.com/Realmajidy/freedom-way/releases). Always run `FreedomWay.exe` from the extracted root folder.

---

## What It Does

- **Finds working servers:** Tests reachability before connecting and spreads checks across different subnets instead of retrying duplicate entries.
- **System Proxy & TUN:** Switch between `Clear Proxy`, `System Proxy`, and `TUN`. Turning on TUN keeps the server you are already using and rolls back if TUN fails.
- **Exit country globe:** Shows your active exit country and connection path on an offline interactive globe.
- **Private personal configs:** Import configs via `Ctrl+V`, file, or QR code. Everything stays local on your PC and is never shared.
- **Country failover:** Lock automatic switching to a single country or a priority order of countries.
- **Built-in checks:** IP/DNS status check, one-click troubleshooter, and redacted diagnostic export in Settings.
- **Protocols:** VLESS, Reality, VMess, Trojan, Shadowsocks, Hysteria2, TUIC, WireGuard, SOCKS, HTTP/S, and more (via `sing-box`).

---

## Quick Start

1. Download the **Full** or **Portable** zip above.
2. Extract it to a folder where you have write access.
3. Open `FreedomWay.exe`.
   - **System Proxy** runs without Administrator rights.
   - **TUN** asks for Administrator permission once and keeps your current connection.

---

## Verify Integrity (SHA-256)

```powershell
Get-FileHash -Algorithm SHA256 .\FreedomWay-1.7.0-win-x64.zip
Get-FileHash -Algorithm SHA256 .\FreedomWay-1.7.0-portable-win-x64.zip
```

| File | SHA-256 |
| --- | --- |
| `FreedomWay-1.7.0-win-x64.zip` | `8154435620D17CA40F2788727E4615565B55322D248CC8F8B52379D83D2EF4D5` |
| `FreedomWay-1.7.0-portable-win-x64.zip` | `AD3D77A661B549102E93955FD681F08121D85089DEE12D5803847C474665B1FF` |
| `FreedomWay.exe` | `55655719924B3DB3E0107039B22DA2BF97DE4D3AD97D9757D3F7FC9DCBC5D136` |
| `FreedomWay.Helper.exe` | `F53246CD0602400985FC1ADAE18C8B82057DA91DBA3123DB2EF106295C29E4A6` |
| `engines/sing-box/sing-box.exe` | `3B05BED4DCBFCAF2CEA3DE786486D8BCC0354582B104A31DB67C3A7C27FF9B2C` |
| `engines/wintun/wintun.dll` | `E5DA8447DC2C320EDC0FC52FA01885C103DE8C118481F683643CACC3220DAFCE` |

---

## Notes

- **Closed-source:** Free to download and use from official Releases; source code is not public. See [LICENSE](LICENSE).
- **Unsigned build:** Windows SmartScreen may show a warning on first launch. Verify the `SHA-256` hash above before running.
- **Public servers:** Operators of free/public servers can see connection metadata and unencrypted traffic. Use your own trusted configs for sensitive work.
- **Third-party components:** Includes unmodified `sing-box v1.14.9` (`GPL-3.0-or-later`) and `Wintun 0.14.1`. Details in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
