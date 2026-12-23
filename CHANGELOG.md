# Changelog

All notable user-facing changes for official **Freedom Way** releases are documented here.

---

## [1.7.0] — 2026-12-23

### English
- **Persistent active config on `Enable Tun`:** Turning on Wintun TUN mode now keeps your exact connected server across elevation, persists the pending switch safely in local storage, adds automatic rollback to the previous mode on the same server if TUN fails, and grants a 10-second Autopilot stabilization grace period after tunnel startup.
- **Independent smooth motion & upgraded 3D Globe:** Added an in-app **Animations & Motion** mode (`Full`, `Follow Windows`, `Reduced`) so smooth transitions remain active even when Windows visual effects are set to *Best Performance*. Added gentle ambient idle globe rotation (`~4.2°/s`), 3-layer GPU Composition connecting rings, and an honest curved incoming arc toward the active exit country.
- **Endpoint diversification:** Smart ranking now groups duplicate `/24` IPv4 subnet clones and shared `server:port` entries behind distinct endpoints so failover and Smart Connect test genuinely different routes first.
- **Official-release diagnostics & transparency in Settings:** Added the **Animations & Motion** selector, one-click **Run Troubleshooter** checklist, **Export Redacted Report** (writes a secret-free diagnostic `.txt` report), and an in-app **Privacy & Open-Source Attribution** section.
- **Verified build quality:** Pure monochrome black-and-white native WinUI 3 UI, English LTR interface, zero WebView2 dependency, `49/49` automated platform checks and `47/47` core engine checks passed, and clean isolated smoke tests across both `Full` and `Portable` editions.

### فارسی
- **حفظ دقیق کانفیگ فعال هنگام `Enable Tun`:** فعال کردن حالت Wintun TUN اکنون سرور متصل فعلی شما را در تمام مراحل ارتقای دسترسی حفظ می‌کند، در صورت خطا به‌صورت خودکار روی همان سرور به حالت قبلی برمی‌گردد (Rollback) و پس از ساخت تونل، مهلت تثبیت ۱۰ ثانیه‌ای برای Autopilot اعمال می‌کند.
- **انیمیشن‌های مستقل و ارتقای کره سه‌بعدی:** گزینه **Animations & Motion** (`Full`، `Follow Windows` و `Reduced`) اضافه شد تا انیمیشن‌ها حتی روی تنظیمات *Best Performance* ویندوز هم روان اجرا شوند. چرخش نرم پس‌زمینه کره (`~4.2°/s`)، سه حلقه GPU Composition هنگام اتصال و کمان مسیر مقصد نیز ارتقا یافت.
- **تنوع‌بخشی هوشمند سرورها:** الگوریتم انتخاب هوشمند، کلون‌های هم‌ساب‌نت `/24` و آدرس‌های تکراری `server:port` را عقب‌تر می‌گذارد تا `Smart Connect` و Failover مسیرهای واقعاً متفاوت را اولویت دهند.
- **ابزارهای عیب‌یابی و آمادگی نسخه رسمی در Settings:** انتخابگر حرکت، چک‌لیست یک‌کلیکه **Run Troubleshooter**، خروجی گزارش بدون اطلاعات محرمانه (**Export Redacted Report**) و بخش **Privacy & Open-Source Attribution** اضافه شد.
- **تایید کیفیت نسخه:** رابط کاربری کاملاً نیتیو WinUI 3، بدون هیچ وابستگی به WebView2، با پاس شدن تمام تست‌های خودکار و تست اجرای ایزوله روی هر دو نسخه `Full` و `Portable`.
