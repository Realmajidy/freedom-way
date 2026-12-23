# Changelog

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
