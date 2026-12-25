<div align="center">

<img src="assets/hero.png" alt="Freedom Way" width="100%" />

<br />

<p>
  <a href="README.md"><strong>English</strong></a> &nbsp;·&nbsp; <strong>فارسی</strong>
</p>

<p dir="rtl">
  برنامه ویندوزی برای پیدا کردن اتصال‌های سالم، جابه‌جایی ساده بین System Proxy و TUN و نگهداری خصوصی کانفیگ‌های شخصی.
</p>

<p dir="rtl">
  <a href="https://github.com/Realmajidy/freedom-way/releases/latest"><strong>دانلود v1.8.0</strong></a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">تغییرات</a> &nbsp;·&nbsp;
  <a href="SECURITY.md">امنیت</a> &nbsp;·&nbsp;
  <a href="https://github.com/Realmajidy/freedom-way/issues">گزارش مشکل</a>
</p>

</div>

---

<div dir="rtl" align="right">

<h2>دانلود — نسخه 1.8.0</h2>

<p>برای <strong>ویندوز 10 و 11 (۶۴ بیتی)</strong> — نیاز به نصب برنامه اضافه ندارد.</p>

<table width="100%">
  <thead>
    <tr>
      <th align="right">نسخه</th>
      <th align="left">فایل</th>
      <th align="center">حجم</th>
      <th align="right">توضیح</th>
      <th align="center">لینک</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="right"><strong>Full</strong></td>
      <td align="left" dir="ltr"><code>FreedomWay-1.8.0-win-x64.zip</code></td>
      <td align="center" dir="ltr">100.10 MB</td>
      <td align="right">استفاده عادی روی سیستم (ذخیره داده در پروفایل کاربر)</td>
      <td align="center"><a href="https://github.com/Realmajidy/freedom-way/releases/download/v1.8.0/FreedomWay-1.8.0-win-x64.zip">دانلود</a></td>
    </tr>
    <tr>
      <td align="right"><strong>Portable</strong></td>
      <td align="left" dir="ltr"><code>FreedomWay-1.8.0-portable-win-x64.zip</code></td>
      <td align="center" dir="ltr">100.10 MB</td>
      <td align="right">ذخیره تمام داده‌ها داخل پوشه <code>data\</code> (مناسب فلش)</td>
      <td align="center"><a href="https://github.com/Realmajidy/freedom-way/releases/download/v1.8.0/FreedomWay-1.8.0-portable-win-x64.zip">دانلود</a></td>
    </tr>
    <tr>
      <td align="right"><strong>Checksums</strong></td>
      <td align="left" dir="ltr"><code>SHA256SUMS.txt</code></td>
      <td align="center" dir="ltr">&lt; 1 KB</td>
      <td align="right">هش فایل‌ها برای بررسی اصالت</td>
      <td align="center"><a href="https://github.com/Realmajidy/freedom-way/releases/download/v1.8.0/SHA256SUMS.txt">مشاهده</a></td>
    </tr>
  </tbody>
</table>

<p>تمام نسخه‌ها در <a href="https://github.com/Realmajidy/freedom-way/releases">صفحه Releases</a> موجود است. همیشه فایل <code>FreedomWay.exe</code> را از ریشه پوشه استخراج‌شده اجرا کنید.</p>

<hr />

<h2>امکانات</h2>

<ul>
  <li><strong>پیدا کردن سرور سالم:</strong> قبل از اتصال تست واقعی HTTPS می‌گیرد، بر اساس تأخیر و سرعت واقعی رتبه‌بندی می‌کند و بین ساب‌نت‌های مختلف تنوع می‌دهد.</li>
  <li><strong>Pool خودکار (<code>urltest</code>):</strong> ترکیب ۲ تا ۵ سرور تأییدشده برای جابه‌جایی سریع هنگام افت یا قطع مسیر، با حفظ Pool موقع تغییر TUN و دسترسی Admin.</li>
  <li><strong>پشتیبانی از OpenVPN و چند پروتکل:</strong> دریافت و پیش‌فیلتر سریع سرورهای VPNGate OpenVPN، به‌همراه VLESS، Reality، VMess، Trojan، Shadowsocks، Hysteria2، TUIC، WireGuard، SOCKS و HTTP/S (از طریق <code>sing-box</code>).</li>
  <li><strong>پروکسی سیستم و TUN:</strong> جابه‌جایی بین <code>Clear Proxy</code>، <code>System Proxy</code> و <code>TUN</code> با fallback خودکار <code>mixed → gvisor → system</code>.</li>
  <li><strong>Failover واقعی DNS داخل تونل:</strong> بازگشت خودکار از DoH اصلی به سرور پشتیبان IP-literal داخل تونل و پشتیبانی اختیاری از bypass دامنه‌های دلخواه.</li>
  <li><strong>ابزارهای شبکه و مصرف اینترنت:</strong> تست UDP، اسکن IP تمیز CDN، تنظیم خودکار endpoint و MTU برای WARP، یادگیری بهترین پروتکل روی هر اینترنت و نمایش مصرف هر برنامه در حالت VPN و مستقیم.</li>
  <li><strong>کره تعاملی:</strong> نمایش کشور خروجی فعلی و مسیر اتصال روی کره زمین آفلاین با رندر سبک‌تر و مصرف CPU پایین در حالت بیکار.</li>
  <li><strong>کانفیگ شخصی و خصوصی:</strong> وارد کردن کانفیگ با <code>Ctrl+V</code>، فایل یا QR Code. اطلاعات فقط روی سیستم خودتان می‌ماند و جایی ارسال نمی‌شود.</li>
  <li><strong>تغییر خودکار روی کشور دلخواه و عیب‌یابی:</strong> قفل روی یک کشور یا ترتیب کشورها، عیب‌یاب یک‌کلیکه و خروجی گزارش بدون اطلاعات حساس.</li>
</ul>

<hr />

<h2>شروع سریع</h2>

<ol>
  <li>نسخه <strong>Full</strong> یا <strong>Portable</strong> را دانلود کنید.</li>
  <li>فایل zip را در یک پوشه عادی استخراج کنید.</li>
  <li><code>FreedomWay.exe</code> را اجرا کنید.
    <ul>
      <li>حالت <strong>System Proxy</strong> بدون دسترسی Admin کار می‌کند.</li>
      <li>حالت <strong>TUN</strong> یک‌بار اجازه Admin می‌گیرد و اتصال یا Pool فعلی شما را نگه می‌دارد.</li>
    </ul>
  </li>
</ol>

<hr />

<h2>بررسی هش فایل (SHA-256)</h2>

</div>

```powershell
Get-FileHash -Algorithm SHA256 .\FreedomWay-1.8.0-win-x64.zip
Get-FileHash -Algorithm SHA256 .\FreedomWay-1.8.0-portable-win-x64.zip
```

<div dir="rtl" align="right">

<table width="100%">
  <thead>
    <tr>
      <th align="left">فایل</th>
      <th align="left">SHA-256</th>
    </tr>
  </thead>
  <tbody>
    <tr><td align="left" dir="ltr"><code>FreedomWay-1.8.0-win-x64.zip</code></td><td align="left" dir="ltr"><code>2EDCFB6DAA38136222C5A6C8FB47B81873FC531BB8A60393DC53F345DF30986B</code></td></tr>
    <tr><td align="left" dir="ltr"><code>FreedomWay-1.8.0-portable-win-x64.zip</code></td><td align="left" dir="ltr"><code>2EBCBA3B1003F353AEAA36510864E3F9F7CD4EDA789630795FA3AEE4EE4F0C85</code></td></tr>
    <tr><td align="left" dir="ltr"><code>FreedomWay.exe</code></td><td align="left" dir="ltr"><code>0D145C6355809D31B0E1DF295F3FF0E9ED18C49C8F5D4DF56F168ABD4BBAA161</code></td></tr>
    <tr><td align="left" dir="ltr"><code>FreedomWay.Helper.exe</code></td><td align="left" dir="ltr"><code>F4CA3B7AD96ED2CC9D458A6D1323161BC860B0600C82533615BB50498607D467</code></td></tr>
    <tr><td align="left" dir="ltr"><code>waypoint_core.dll</code></td><td align="left" dir="ltr"><code>C8B25B4E0E247162E1FA17818B7C8E7940AEA459507DA60A23D9C8D14D297400</code></td></tr>
    <tr><td align="left" dir="ltr"><code>engines/sing-box/sing-box.exe</code></td><td align="left" dir="ltr"><code>3B05BED4DCBFCAF2CEA3DE786486D8BCC0354582B104A31DB67C3A7C27FF9B2C</code></td></tr>
    <tr><td align="left" dir="ltr"><code>engines/wintun/wintun.dll</code></td><td align="left" dir="ltr"><code>E5DA8447DC2C320EDC0FC52FA01885C103DE8C118481F683643CACC3220DAFCE</code></td></tr>
  </tbody>
</table>

<hr />

<h2>نکات</h2>

<ul>
  <li><strong>نسخه داخلی:</strong> انتشار <code>v1.8.0</code> روی گیتهاب شامل بیلد داخلی <code>2.3.2</code> است.</li>
  <li><strong>متن‌باز نیست:</strong> دانلود نسخه رسمی رایگان است، اما سورس‌کد منتشر نمی‌شود. <a href="LICENSE">LICENSE</a></li>
  <li><strong>بدون امضای دیجیتال:</strong> ممکن است SmartScreen ویندوز در اولین اجرا هشدار دهد؛ پیش از اجرا هش <code>SHA-256</code> را چک کنید.</li>
  <li><strong>سرورهای عمومی:</strong> مدیران سرورهای رایگان می‌توانند متادیتا و ترافیک رمزنشده را ببینند. برای کارهای حساس از کانفیگ مورداعتماد خود استفاده کنید.</li>
  <li><strong>اجزای شخص ثالث:</strong> از <code>sing-box v1.14.9</code> (<code>GPL-3.0-or-later</code>) و <code>Wintun 0.14.1</code> استفاده می‌شود. جزئیات در <a href="THIRD_PARTY_NOTICES.md">THIRD_PARTY_NOTICES.md</a>.</li>
</ul>

</div>