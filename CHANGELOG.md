# Changelog

## [1.8.0] — 2026-12-25 *(internal build 2.3.2)*

### English

**New features**
- **OpenVPN support & fast pre-filter:** Added VPNGate mirror sync with handshake pre-filtering and native `sing-box` `openvpn-client` execution (including `auth` directives like `SHA1` and `fallback_remotes` retries).
- **Auto-failover `urltest` pools:** Combine 2–5 verified servers into a single balancing pool that stays intact when switching TUN or applying routing rules.
- **Adaptive network tools:** Added per-ISP protocol learning (bandit stats), outbound UDP probe, Cloudflare/Fastly/Gcore clean anycast IP scanner with auto-apply, and WARP endpoint/MTU tuner.
- **Server-side paged Explore:** `query_nodes_page` loads pages directly from SQLite with delay, speed, stability, jitter, packet loss, and `Reachable` / `Fast` filters.
- **Per-app data usage & native COM helper:** Added per-application VPN vs. direct traffic tracking and a hardened native Windows COM helper for Kill Switch and WinHTTP rules.
- **In-tunnel DNS failover & optional direct bypass:** Added automatic failover to a secondary IP-literal DoH resolver inside the tunnel plus optional `direct_dns_suffixes` bypass.

**Bug fixes**
- Fixed OpenVPN and WireGuard `endpoint is not ready yet` errors by retrying traffic verification during slow initial handshakes (`probe_tunnel_with_retry`).
- Fixed unreferenced `remote-dns-backup` in `sing-box 1.14.9` using `evaluate` + `respond` failover rules, switched Quad9/Google DoH profiles to IP literals (`9.9.9.9` / `8.8.8.8`), and attached `domain_resolver` to custom hostname DoH servers.
- Added `mixed → gvisor → system` stack fallback when enabling TUN, stopped silent pool collapse on TUN or App Routing reconnect, added retry matrix and bandit recording to pools, and preserved `active_pool_ids` across elevation restarts.
- Kept OpenVPN `auth`, `remote-cert-tls`, and compression metadata in the parser, retried `fallback_remotes`, and resolved `unused_mut` warnings.
- Improved speed test accuracy (timing starts after HTTP headers, plus fallback endpoint), fixed low-throughput scoring tier inversion, limited preferred-country bonus to verified observed exits, gated IPv6 probes on `prefer_ipv4` to avoid stalls, and added `geojs.io` geo fallback.
- Restored 3-page Telegram preview pagination, normalized `t.me/<channel>` URLs to `/s/`, and cleared stale ETags on `HTTP 304` when a source has zero local nodes.
- Fixed stale adaptive stats when opening Network, stopped `procDebounce` and toast timers on unload, added a re-entrancy guard on App Data Usage refresh, clarified local privacy copy and `0 / N` healthy KPI on Discovery, hardened named-pipe I/O with timeouts and `ERR command_too_long` in `FreedomWay.Helper.exe`, switched WireGuard keygen to Windows `BCryptGenRandom`, and replaced silent empty catches with traced/typed handling.
- Cached globe geometry with throttled rendering for lower idle CPU usage.

### فارسی

**قابلیت‌های جدید**
- **پشتیبانی از OpenVPN و پیش‌فیلتر سریع:** افزودن mirrorهای VPNGate با تست اولیه‌ی handshake و اجرای نیتیو در `sing-box` (شامل پشتیبانی از دستور `auth` مثل `SHA1` و retry روی `fallback_remotes`).
- **Pool خودکار (`urltest`):** ترکیب ۲ تا ۵ سرور تأییدشده در یک گروه متعادل‌ساز که موقع تغییر TUN و اعمال قوانین App Routing حفظ می‌شود.
- **ابزارهای تطبیقی شبکه:** یادگیری بهترین پروتکل روی هر اینترنت، تست UDP خروجی، اسکنر IP تمیز CDN با اعمال خودکار غیرمخرب، و تنظیم‌کننده‌ی endpoint/MTU برای WARP.
- **صفحه‌بندی سریع در Explore:** خواندن صفحه‌ای سرورها از SQLite به‌همراه نمایش تأخیر، سرعت، پایداری، jitter، packet loss و فیلترهای `Reachable` و `Fast`.
- **مصرف اینترنت هر برنامه و Helper نیتیو:** نمایش مصرف ترافیک VPN و مستقیم به تفکیک برنامه و مدیریت Kill Switch/WinHTTP از طریق helper بومی Windows COM.
- **Failover واقعی DNS داخل تونل:** جابه‌جایی خودکار از DoH اصلی به سرور پشتیبان IP-literal و امکان bypass اختیاری دامنه‌های دلخواه.

**باگ‌های رفع‌شده**
- رفع خطای `endpoint is not ready yet` در OpenVPN و WireGuard با اضافه کردن فرصت retry برای handshake (`probe_tunnel_with_retry`).
- رفع بلااستفاده ماندن `remote-dns-backup` در `sing-box 1.14.9` با قواعد `evaluate` + `respond`، تبدیل DoH گوگل و Quad9 به IP ثابت (`8.8.8.8` / `9.9.9.9`) و تنظیم `domain_resolver` برای DoH دامنه‌ای.
- افزودن fallback خودکار `mixed → gvisor → system` برای TUN، جلوگیری از سقوط بی‌صدای Pool به تک‌نود در TUN و App Routing، افزودن retry و bandit به Pool و حفظ `active_pool_ids` پس از ری‌استارت elevation.
- حفظ اطلاعات `auth`، `remote-cert-tls` و فشرده‌سازی در parser OpenVPN، استفاده‌ی واقعی از `fallback_remotes` و رفع هشدارهای `unused_mut`.
- اصلاح دقت تست سرعت (شروع زمان‌سنجی پس از headerها + سرور پشتیبان)، رفع وارونگی رتبه‌بندی برای سرعت‌های خیلی پایین، محدود کردن امتیاز کشور ترجیحی به کشور واقعی مشاهده‌شده، جلوگیری از مکث IPv6 وقتی `prefer_ipv4` فعال است و افزودن fallback `geojs.io`.
- بازگرداندن صفحه‌بندی ۳ صفحه‌ای تلگرام، نرمال‌سازی لینک‌های `t.me/<channel>` به `/s/` و پاک کردن ETag کهنه هنگام `HTTP 304` اگر نود محلی وجود نداشته باشد.
- رفع خالی ماندن برچسب‌های تطبیقی در صفحه‌ی Network، توقف تایمرهای `procDebounce` و Toast هنگام خروج از صفحه، افزودن قفل re-entrancy در App Data Usage، اصلاح متن حریم خصوصی و KPI در Discovery، مقاوم‌سازی pipe با timeout و خطای `ERR command_too_long` در `FreedomWay.Helper.exe`، تولید کلید WireGuard با `BCryptGenRandom` و حذف `catch`های خالی.
- کش کردن هندسه‌ی کره زمین و محدود کردن نرخ رندر برای کاهش مصرف CPU در حالت بیکار.

---

## [1.7.0] — 2026-12-23

### English
- **Keep active server when enabling TUN:** Your connected config stays selected across elevation. If TUN fails to start, the app rolls back to the previous mode on the same server, and Autopilot waits 10 seconds before checking again.
- **Motion setting & smoother globe:** Added **Settings → Animations & Motion** (`Full`, `Follow Windows`, `Reduced`), continuous slow idle rotation on the globe, clearer connecting rings, and an exit arc while connected.
- **Better endpoint variety:** Smart Connect avoids getting stuck retrying duplicate servers from the same `/24` subnet.
- **Diagnostics in Settings:** Added **Run Troubleshooter**, **Export Redacted Report** (strips secrets before saving), and **Privacy & Open-Source Attribution**.

### فارسی
- **حفظ کانفیگ هنگام `Enable Tun`:** سرور فعلی بعد از ارتقای دسترسی Admin حفظ می‌شود. اگر TUN بالا نیاید خودکار روی همان سرور به حالت قبلی برمی‌گردد و Autopilot ۱۰ ثانیه صبر می‌کند تا تونل پایدار شود.
- **تنظیم انیمیشن و کره روان‌تر:** اضافه شدن **Settings → Animations & Motion** (`Full`، `Follow Windows`، `Reduced`)، چرخش آرام کره در حالت بیکار و نمایش واضح‌تر وضعیت اتصال.
- **تنوع بهتر در انتخاب سرور:** جلوگیری از گیر کردن Smart Connect روی سرورهای تکراری و هم‌ساب‌نت `/24`.
- **ابزارهای عیب‌یابی:** اضافه شدن **Run Troubleshooter** و **Export Redacted Report** (گزارش بدون اطلاعات محرمانه) داخل Settings.