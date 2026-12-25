# Freedom Way v1.8.0

Windows 10 / 11 (`x64`) · English & فارسی · *(Internal build `2.3.2`)*

## Downloads

| Edition | File | Size | SHA-256 |
| --- | --- | ---: | --- |
| **Full** | `FreedomWay-1.8.0-win-x64.zip` | 100.10 MB | `2EDCFB6DAA38136222C5A6C8FB47B81873FC531BB8A60393DC53F345DF30986B` |
| **Portable** | `FreedomWay-1.8.0-portable-win-x64.zip` | 100.10 MB | `2EBCBA3B1003F353AEAA36510864E3F9F7CD4EDA789630795FA3AEE4EE4F0C85` |
| **Checksums** | `SHA256SUMS.txt` | < 1 KB | Included in assets |

Extract and run `FreedomWay.exe` from the root folder.

## What's New

- **OpenVPN support & fast pre-filter:** Syncs VPNGate mirrors, pre-filters reachable relays, and connects natively through `sing-box` (supports `auth` like `SHA1` and `fallback_remotes` retries).
- **Auto-failover `urltest` pools:** Group 2–5 verified servers into one balancing pool that survives TUN switches and App Routing reconnects.
- **Adaptive network tools:** Per-ISP protocol learning, UDP reachability check, Clean Anycast CDN IP scanner with auto-apply, and WARP endpoint/MTU tuner.
- **Faster Explore & paging:** SQLite-backed pagination (`query_nodes_page`) with speed, delay, stability, jitter, loss, and `Reachable` / `Fast` filters.
- **Per-app data usage & native helper:** Track VPN vs. direct traffic per app and manage Kill Switch / WinHTTP with the hardened native Windows COM helper.
- **In-tunnel DNS failover:** Automatic failover to a secondary IP-literal DoH resolver plus optional direct DNS suffix bypass.

## Bug Fixes

- **OpenVPN & WireGuard handshake fix:** Added retry wait during async endpoint handshakes so `endpoint is not ready yet` no longer causes false failures or quarantines.
- **DNS failover fix:** Wired `evaluate` + `respond` rules to activate `remote-dns-backup` in `sing-box 1.14.9`, switched Quad9/Google DoH to IP literals (`9.9.9.9` / `8.8.8.8`), and added `domain_resolver` for hostname DoH servers.
- **TUN & pool reliability:** Added `mixed → gvisor → system` stack fallback on TUN enable, stopped silent pool collapse on TUN or App Routing reconnect, added retry/bandit parity to pools, and preserved `active_pool_ids` across elevation restarts.
- **Parser & discovery fixes:** Kept OpenVPN `auth`/`remote-cert-tls`/compression metadata, retried `fallback_remotes`, restored 3-page Telegram preview paging, normalized `t.me/<channel>` URLs to `/s/`, and cleared stale ETags on `HTTP 304` when local storage has no nodes for that source.
- **Benchmark, scoring & IP fixes:** Timed downloads after HTTP headers with a fallback test URL, fixed low-throughput scoring tier inversion, limited preferred-country bonus to verified observed exits, gated IPv6 probes on `prefer_ipv4`, and added `geojs.io` fallback.
- **UI & hardening:** Fixed stale adaptive labels on Network, stopped `procDebounce` and toast timers on unload, added re-entrancy guard in App Data Usage, updated Discovery privacy copy & KPI count, added `OVERLAPPED` pipe timeouts & `ERR command_too_long` in `FreedomWay.Helper.exe`, switched WireGuard keygen to `BCryptGenRandom`, and replaced silent empty catches with typed/traced handling.
- **Performance:** Cached globe geometry with throttled rendering (`0s` idle CPU across 4s idle check).

---

## قابلیت‌های جدید

- **پشتیبانی از OpenVPN و پیش‌فیلتر سریع:** دریافت خودکار mirrorهای VPNGate، پیش‌فیلتر سرورهای در دسترس و اتصال مستقیم از طریق `sing-box` (با پشتیبانی از `auth` مثل `SHA1` و retry روی `fallback_remotes`).
- **Pool خودکار (`urltest`):** ترکیب ۲ تا ۵ سرور تأییدشده در یک گروه که موقع تغییر TUN و اعمال قوانین App Routing حفظ می‌شود.
- **ابزارهای تطبیقی شبکه:** یادگیری بهترین پروتکل برای هر اینترنت، تست UDP، اسکنر IP تمیز CDN با اعمال خودکار، و تنظیم‌کننده‌ی endpoint/MTU برای WARP.
- **Explore سریع‌تر با صفحه‌بندی:** خواندن صفحه‌ای سرورها از SQLite به‌همراه سرعت، تأخیر، پایداری، jitter، packet loss و فیلترهای `Reachable` / `Fast`.
- **مصرف اینترنت هر برنامه و Helper نیتیو:** نمایش مصرف ترافیک VPN و مستقیم برای هر برنامه و کنترل Kill Switch/WinHTTP از طریق helper بومی Windows COM.
- **Failover واقعی DNS داخل تونل:** بازگشت خودکار به DoH پشتیبان IP-literal و پشتیبانی اختیاری از bypass دامنه‌های دلخواه.

## باگ‌های رفع‌شده

- **رفع خطای `endpoint is not ready yet` در OpenVPN و WireGuard:** افزودن انتظار و retry واقعی برای handshake اولیه تا سرورهای سالم اشتباهاً مرده یا قرنطینه نشوند.
- **اصلاح failover DNS:** فعال‌سازی واقعی `remote-dns-backup` در `sing-box 1.14.9` با قواعد `evaluate` + `respond`، تبدیل Quad9/Google DoH به IP ثابت (`9.9.9.9` / `8.8.8.8`) و تنظیم `domain_resolver` برای DoH دامنه‌ای.
- **پایداری TUN و Pool:** fallback خودکار `mixed → gvisor → system` هنگام فعال کردن TUN، جلوگیری از سقوط بی‌صدای Pool به تک‌نود در TUN و App Routing، افزودن retry و bandit به Pool و حفظ `active_pool_ids` پس از elevation.
- **اصلاح Parser و Discovery:** نگهداری `auth`، `remote-cert-tls` و فشرده‌سازی در OpenVPN، استفاده از `fallback_remotes`، صفحه‌بندی ۳ صفحه‌ای تلگرام، نرمال‌سازی `t.me/<channel>` به `/s/` و پاک کردن ETag کهنه در پاسخ `HTTP 304` برای منابع بدون نود محلی.
- **اصلاح تست سرعت، امتیازدهی و IP:** شروع زمان‌سنجی دانلود پس از headerها + سرور پشتیبان، رفع وارونگی امتیاز برای سرعت‌های بسیار پایین، محدود کردن امتیاز کشور ترجیحی به کشور مشاهده‌شده، کنترل probe IPv6 بر اساس `prefer_ipv4` و افزودن fallback `geojs.io`.
- **UI و مقاوم‌سازی:** به‌روزرسانی خودکار برچسب‌های تطبیقی در Network، توقف تایمرهای `procDebounce` و Toast هنگام خروج، محافظ re-entrancy در App Data Usage، اصلاح متن حریم خصوصی و KPI در Discovery، timeout و `ERR command_too_long` روی pipe در `FreedomWay.Helper.exe`، استفاده از `BCryptGenRandom` برای کلید WireGuard و حذف `catch`های خالی.
- **کارایی:** کش هندسه‌ی کره زمین و کنترل نرخ رندر برای کاهش مصرف CPU در حالت بیکار.

---

Builds are unsigned — verify `SHA-256` before running. Third-party notices: `THIRD_PARTY_NOTICES.md`.