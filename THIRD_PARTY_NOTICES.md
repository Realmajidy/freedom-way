# Third-Party Software Notices

Freedom Way release packages include or interact with unmodified third-party software components and public-domain datasets. Required copyright notices, license terms, and integration boundaries are listed below.

---

## 1. sing-box (`v1.14.9`)

- **Component:** External connection engine binary (`engines/sing-box/sing-box.exe`, `libcronet.dll`)
- **Upstream Repository:** https://github.com/SagerNet/sing-box
- **Pinned Revision:** `45705f2fd5aaece9b64ee55802b5ec04e658c6a0`
- **Copyright:** Copyright (C) 2022 by nekohasekai `<contact-sagernet@sekai.icu>`
- **License:** GNU General Public License v3.0 or later (`GPL-3.0-or-later`) + upstream branding restriction
- **Integration Boundary:** `sing-box` is shipped unmodified and executed strictly as a separate external child process. Freedom Way does not claim official affiliation with or endorsement by SagerNet or `sing-box`.
- **Source Code Notice (GPLv3 Section 6):** The upstream `LICENSE` file is preserved verbatim inside `engines/sing-box/LICENSE`. Corresponding source code for the unmodified `sing-box v1.14.9` binary is available directly from the official upstream repository above (tag `v1.14.9`, commit `45705f2fd5aaece9b64ee55802b5ec04e658c6a0`), and the maintainer honors written requests for the corresponding source code of any bundled GPL component distributed alongside a release for at least three years.

---

## 2. Wintun (`0.14.1`)

- **Component:** Layer-3 virtual TUN driver library (`engines/wintun/wintun.dll`, amd64)
- **Upstream Website:** https://www.wintun.net/
- **Copyright:** WireGuard LLC
- **License:** WireGuard LLC Prebuilt Binaries License (preserved verbatim in `engines/wintun/LICENSE.txt`)
- **Integration Boundary:** Distributed unmodified and accessed solely through its Permitted API (`wintun.h`) when TUN mode is enabled. Freedom Way does not imply endorsement by WireGuard LLC, WireGuard, or Wintun.

---

## 3. Algorithmic Reference Attribution (MIT)

- **Notice:** Selected networking resilience concepts incorporate adaptations inspired by MIT-licensed work.
- **Copyright:** Copyright (c) 2026 Dariush Khosrowan
- **License:** MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

---

## 4. Runtime, UI & Utility Libraries

- **Windows App SDK (`Microsoft.WindowsAppSDK`)** — Microsoft Software License Terms
- **.NET 10 Runtime / SDK** — MIT License (Microsoft)
- **Rust Ecosystem Crates** — Dual-licensed Apache-2.0 / MIT (including bundled SQLite public domain, `rustls` Apache-2.0/ISC/MIT, `tokio` MIT)
- **QRCoder (`1.6.0`)** — MIT License (https://github.com/codebude/QRCoder)
- **ZXing.Net (`0.16.10`)** — Apache-2.0 License (https://github.com/micjahn/ZXing.Net)

---

## 5. Geographic & Visual Assets

- **Natural Earth 110m Countries** — Public Domain (https://www.naturalearthdata.com/)
- **Country Flags** — Public-domain flag depictions embedded locally for offline rendering (FlagCDN style set)
