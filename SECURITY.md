# Security & Privacy Policy

## Supported Versions

| Version | Supported |
| --- | --- |
| `1.7.x` (latest) | Yes |
| `< 1.7.0` | No — please upgrade to the latest official release |

## Integrity & Authenticity

Always download **Freedom Way** exclusively from this repository's official **GitHub Releases** page and verify the `SHA-256` checksum listed in `SHA256SUMS.txt` before running any executable.

Official releases:
- Do **not** require installing WebView2, Electron, Tauri, or an external browser runtime.
- Do **not** send telemetry or analytics to any developer server.
- Store personal configurations, vault entries, and preferences strictly locally inside SQLite (using Windows DPAPI encryption for sensitive fields).
- Never broadcast or upload your private/personal configurations.

## Important User Safety Notice

- **Public endpoints:** Unknown third-party or public proxy/VPN operators may observe connection metadata (such as destination IPs and timing) and unencrypted traffic. Always use trusted endpoints or your own private configurations for sensitive tasks.
- **Administrator privileges:** Standard browsing and System Proxy mode run without Administrator elevation. Windows `Wintun` TUN mode requests elevation only when explicitly activated.
- **Diagnostic reports:** When filing a bug report, use **Settings → Export Redacted Report** so secrets, credentials, and private server identifiers are automatically stripped before sharing. Never paste raw `vless://`, `vmess://`, `trojan://`, `ss://`, WireGuard keys, or subscription URLs in public Issues.

## Reporting a Vulnerability

If you discover a security vulnerability, privilege escalation flaw, leak, or integrity issue:

1. **Do NOT open a public Issue.**
2. Use GitHub's **Private Vulnerability Reporting** (`Security → Report a vulnerability`) in this repository, if enabled, or contact the maintainer privately through the profile linked on this repository.
3. Include:
   - Freedom Way version (e.g., `v1.7.0`) and edition (`Full` / `Portable`)
   - Windows version (`10` / `11` build number)
   - Minimal reproduction steps and impact
   - Redacted diagnostic output (with all keys, IPs, and URLs removed)

We aim to acknowledge reports promptly and release verified fixes in subsequent official updates.
