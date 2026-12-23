# Freedom Way v1.7.0

**Open Path. Full Control.** · **راه آزاد. کنترل کامل.**

Official closed-source Windows release (self-contained `x64`, native **WinUI 3**, zero **WebView2**, zero telemetry).

---

## Downloads

| Edition | File | Size | SHA-256 |
| --- | --- | ---: | --- |
| **Full Edition** | `FreedomWay-1.7.0-win-x64.zip` | 99.28 MB | `8154435620D17CA40F2788727E4615565B55322D248CC8F8B52379D83D2EF4D5` |
| **Portable Edition** | `FreedomWay-1.7.0-portable-win-x64.zip` | 99.29 MB | `AD3D77A661B549102E93955FD681F08121D85089DEE12D5803847C474665B1FF` |
| **Checksums** | `SHA256SUMS.txt` | < 1 KB | Listed inside release assets |

Always extract and launch from root **`FreedomWay.exe`**.

---

## What's New (English)

- **Active config preserved on `Enable Tun`:** Persists the active node safely across elevation, performs automatic rollback to the previous mode on the exact same server if TUN fails, and adds a 10-second Autopilot stabilization grace period.
- **Independent smooth motion & 3D Globe:** New in-app **Animations & Motion** selector (`Full`, `Follow Windows`, `Reduced`), gentle ambient idle globe rotation (`~4.2°/s`), 3-layer GPU Composition rings, and an honest incoming curved arc toward the active exit country.
- **Endpoint diversification:** Smart ranking separates duplicate `/24` IPv4 subnet clones and repeated `server:port` entries so failover and Smart Connect test genuinely distinct endpoints first.
- **Release-ready diagnostics:** Added **Run Troubleshooter**, **Export Redacted Report** (secret-free `.txt`), and **Privacy & Open-Source Attribution** inside Settings.
- **Verification:** `49/49` platform tests passed, `47/47` core engine tests passed, isolated smoke tests passed for both Full & Portable editions (`0` WebView2, `0` startup/UI errors).

---

## تغییرات نسخه (فارسی)

- **حفظ دقیق کانفیگ فعال هنگام `Enable Tun`:** سرور متصل فعلی در طول ارتقای دسترسی حفظ می‌شود؛ در صورت خطا بازگشت خودکار (Rollback) به حالت قبلی روی همان سرور انجام می‌شود و مهلت تثبیت ۱۰ ثانیه‌ای Autopilot فعال است.
- **انیمیشن مستقل و کره سه‌بعدی ارتقایافته:** انتخابگر **Animations & Motion** (`Full`، `Follow Windows`، `Reduced`)، چرخش نرم پس‌زمینه کره (`~4.2°/s`)، سه حلقه GPU Composition و کمان مسیر مقصد.
- **تنوع‌بخشی هوشمند به سرورها:** گروه‌بندی کلون‌های هم‌ساب‌نت `/24` و آدرس‌های تکراری تا Smart Connect و Failover مسیرهای واقعاً متفاوت را اولویت دهند.
- **عیب‌یابی و شفافیت:** ابزار یک‌کلیکه **Run Troubleshooter**، خروجی گزارش بدون اطلاعات محرمانه (**Export Redacted Report**) و بخش **Privacy & Open-Source Attribution** در تنظیمات.

---

> **Note:** Binaries are unsigned — verify `SHA-256` checksums before running. See `THIRD_PARTY_NOTICES.md` for `sing-box v1.14.9` (`GPL-3.0-or-later`) and `Wintun 0.14.1` notices.
