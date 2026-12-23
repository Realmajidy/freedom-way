<div align="center">

<img src="assets/banner.svg" alt="Freedom Way — Open Path. Full Control." width="100%" />

<br />

<p>
  <img src="assets/freedom-way-icon.png" alt="Freedom Way icon" width="44" height="44" />
</p>

<h3>Open Path. Full Control.</h3>

<p>
  <strong>A native, minimal, high-performance Windows network control platform built with WinUI&nbsp;3 and a Rust core.</strong><br />
  No Electron. No Tauri. No WebView2. Zero telemetry. Official binaries only.
</p>

<p>
  <strong>English</strong> &nbsp;·&nbsp; <a href="README.fa.md"><strong>فارسی (Persian)</strong></a>
</p>

<p>
  <a href="https://github.com/Realmajidy/freedom-way/releases/latest">
    <img src="https://img.shields.io/badge/release-v1.7.0-FFFFFF?style=flat-square&labelColor=141414" alt="Release v1.7.0" />
  </a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-D4D4D4?style=flat-square&labelColor=141414" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/ui-Native%20WinUI%203-D4D4D4?style=flat-square&labelColor=141414" alt="Native WinUI 3" />
  <img src="https://img.shields.io/badge/webview2-None-D4D4D4?style=flat-square&labelColor=141414" alt="No WebView2" />
  <img src="https://img.shields.io/badge/telemetry-Zero-D4D4D4?style=flat-square&labelColor=141414" alt="Zero Telemetry" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/license-Proprietary%20Freeware-A3A3A3?style=flat-square&labelColor=141414" alt="Proprietary Freeware" />
  </a>
</p>

<p>
  <a href="#download"><strong>Download v1.7.0</strong></a> &nbsp;·&nbsp;
  <a href="#highlights">Features</a> &nbsp;·&nbsp;
  <a href="#quick-start">Quick Start</a> &nbsp;·&nbsp;
  <a href="#verify-integrity">SHA-256</a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Changelog</a> &nbsp;·&nbsp;
  <a href="SECURITY.md">Security</a>
</p>

</div>

---

> **Official Binary Distribution Notice:** Freedom Way is **closed-source proprietary software**. Source code is not published in this repository. Use this page to download verified Windows builds, read documentation, verify checksums, and report issues.

<a id="download"></a>

## Download — v1.7.0

Both editions are self-contained for **Windows 10 / 11 (64-bit)** and require no separate .NET runtime or WebView2 installation.

<table>
  <thead>
    <tr>
      <th align="left">Edition</th>
      <th align="left">Package</th>
      <th align="center">Size</th>
      <th align="left">Best For</th>
      <th align="center">Get</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Full Edition</strong></td>
      <td><code>FreedomWay-1.7.0-win-x64.zip</code></td>
      <td align="center">99.28&nbsp;MB</td>
      <td>Standard desktop use (stores app data separately in your user profile)</td>
      <td align="center"><a href="https://github.com/Realmajidy/freedom-way/releases/download/v1.7.0/FreedomWay-1.7.0-win-x64.zip"><strong>Download</strong></a></td>
    </tr>
    <tr>
      <td><strong>Portable Edition</strong></td>
      <td><code>FreedomWay-1.7.0-portable-win-x64.zip</code></td>
      <td align="center">99.29&nbsp;MB</td>
      <td>USB drives &amp; isolated profiles (keeps all data inside <code>data\</code>)</td>
      <td align="center"><a href="https://github.com/Realmajidy/freedom-way/releases/download/v1.7.0/FreedomWay-1.7.0-portable-win-x64.zip"><strong>Download</strong></a></td>
    </tr>
    <tr>
      <td><strong>Checksums</strong></td>
      <td><code>SHA256SUMS.txt</code></td>
      <td align="center">&lt;&nbsp;1&nbsp;KB</td>
      <td>Verify archive &amp; binary integrity before first launch</td>
      <td align="center"><a href="https://github.com/Realmajidy/freedom-way/releases/download/v1.7.0/SHA256SUMS.txt">View</a></td>
    </tr>
  </tbody>
</table>

<sub>Browse every release on the <a href="https://github.com/Realmajidy/freedom-way/releases">Releases page</a>. Always launch from the root <code>FreedomWay.exe</code>.</sub>

---

<a id="highlights"></a>

## Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Interactive 3D Monochrome Globe</h4>
      <p>Offline Natural Earth vector globe with smooth damped rotation, gentle ambient motion, 3-layer GPU Composition rings, solar terminator shading, and curved connection arcs toward your active exit country.</p>
    </td>
    <td width="50%" valign="top">
      <h4>Smart Connect &amp; Endpoint Diversity</h4>
      <p>Live multi-candidate verification tests reachability before committing. Duplicate <code>/24</code> subnet clones and repeated endpoints are diversified automatically so Smart Connect favors genuinely distinct routes.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>System Proxy &amp; Wintun TUN</h4>
      <p>Switch cleanly between <code>Clear Proxy</code>, <code>System Proxy</code>, and <code>Wintun TUN</code>. In <code>v1.7.0</code>, enabling TUN preserves your exact active config across elevation with automatic rollback on failure and a 10-second Autopilot stabilization window.</p>
    </td>
    <td width="50%" valign="top">
      <h4>Personal Vault &amp; Failover Policies</h4>
      <p>Import your own configurations via clipboard (<code>Ctrl+V</code>), drag-and-drop, files, or QR codes. Pin favorites in your private local Vault and lock failover to a strict country or priority chain.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Multi-Protocol Engine Isolation</h4>
      <p>Supports VLESS, Reality, VMess, Trojan, Shadowsocks, Hysteria2, TUIC, WireGuard, SOCKS, HTTP/S, and additional formats through an unmodified, isolated <code>sing-box</code> child process.</p>
    </td>
    <td width="50%" valign="top">
      <h4>Network Checks &amp; Built-In Diagnostics</h4>
      <p>Automatic IP, DNS, and service reachability checks with clear leak indicators, a one-click <strong>Run Troubleshooter</strong> checklist, and <strong>Export Redacted Report</strong> that strips secrets automatically.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Genuine Native WinUI 3</h4>
      <p>Crafted in pure matte black-and-white with native WinUI&nbsp;3 controls and a high-performance Rust core — zero embedded browser, zero WebView2, and an independent <strong>Animations &amp; Motion</strong> selector.</p>
    </td>
    <td width="50%" valign="top">
      <h4>Local-First Privacy</h4>
      <p>Zero developer telemetry. Personal configurations stay strictly local in SQLite with Windows DPAPI encryption for sensitive fields and are never uploaded or shared.</p>
    </td>
  </tr>
</table>

---

## System Requirements

| Requirement | Minimum |
| --- | --- |
| Operating System | Windows 10 (19041+) or Windows 11, 64-bit (`x64`) |
| Architecture | AMD64 / x86-64 |
| Runtime | **None required** (self-contained .NET &amp; Windows App SDK; no WebView2) |
| Administrator Rights | Optional — required **only** when activating `Wintun TUN` mode |
| Disk Space | ~270 MB extracted (~100 MB download) |

---

<a id="quick-start"></a>

## Quick Start

1. **Download** either `FreedomWay-1.7.0-win-x64.zip` (**Full**) or `FreedomWay-1.7.0-portable-win-x64.zip` (**Portable**) from [Releases](https://github.com/Realmajidy/freedom-way/releases/latest).
2. **Extract** the archive to a writable folder (avoid read-only system locations for the Portable edition).
3. **Run `FreedomWay.exe`** from the root of the extracted folder.
   - Standard **System Proxy** mode works immediately without Administrator rights.
   - Enabling **Wintun TUN** requests elevation once and keeps your currently active configuration intact.
   - Optional: use **Settings → Animations &amp; Motion** (`Full`, `Follow Windows`, or `Reduced`) to tune visual smoothness on any Windows performance preset.

---

<a id="verify-integrity"></a>

## Verify Integrity (SHA-256)

Verify your download in PowerShell before running it:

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
| `app/waypoint_core.dll` | `2AC74A356E0FDB2F3BE3FDE06906C359095F17415EBCE8279B2D57C52493A85C` |
| `app/Waypoint.App.dll` | `4D761C06E90CF5F8BAE9F3BD8AFA38E01A8F7406F26608C72DEEBF89C3ADAF79` |
| `engines/sing-box/sing-box.exe` | `3B05BED4DCBFCAF2CEA3DE786486D8BCC0354582B104A31DB67C3A7C27FF9B2C` |
| `engines/wintun/wintun.dll` | `E5DA8447DC2C320EDC0FC52FA01885C103DE8C118481F683643CACC3220DAFCE` |

---

## Transparency, Privacy &amp; Limitations

- **Closed-source release:** Freedom Way binaries are free to download from official Releases, but source code is private and redistribution of modified binaries is prohibited. See [LICENSE](LICENSE).
- **Public server risk:** Unknown third-party or public proxy/VPN servers may observe connection metadata and unencrypted traffic. Use your own trusted private configurations for sensitive accounts.
- **No SmartScreen certificate yet:** Release binaries are currently unsigned. Always verify the `SHA-256` checksum above if Windows Defender SmartScreen prompts on first launch.
- **Network recovery:** If a system proxy session was interrupted unexpectedly, use the disconnect / clear proxy action inside Freedom Way or **Settings → Run Troubleshooter**.
- **Privacy:** Zero telemetry is collected or transmitted. Diagnostic reports exported from Settings automatically redact secrets before saving. See [SECURITY.md](SECURITY.md).

---

## Third-Party Components

Freedom Way interacts with unmodified third-party engines (`sing-box v1.14.9` under `GPL-3.0-or-later` and `Wintun 0.14.1` under WireGuard LLC terms) plus public-domain geographic assets (`Natural Earth`). Full copyright notices, upstream source links, and license texts are documented in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and inside the `engines/` folder of each release.

---

<div align="center">

<sub><strong>FREEDOM WAY</strong> — Open Path. Full Control.</sub><br />
<sub><a href="README.fa.md">نسخه فارسی</a> · <a href="CHANGELOG.md">Changelog</a> · <a href="SECURITY.md">Security</a> · <a href="THIRD_PARTY_NOTICES.md">Third-Party Notices</a> · <a href="LICENSE">License</a></sub>

</div>
