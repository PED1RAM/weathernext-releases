# WeatherNext 3 — Android Releases

مخزن رسمی انتشار نسخه‌های اندروید (APK) اپلیکیشن **WeatherNext 3** — متصل به مدل هوش مصنوعی **Google WeatherNext 3**، مقایسهٔ زندهٔ مدل‌ها (ECMWF / ICON / GFS + رصد METAR)، رادار زنده، هواشناسی مسیر سفر، کیهان و ماهواره‌یاب.

Official Android (APK) release repository for **WeatherNext 3** — powered by **Google WeatherNext 3** AI forecasts, multi-model consensus, live radar, road-trip weather, cosmos tools, and Ku-band satellite finder.

---

## 📥 دانلود آخرین نسخه / Download Latest Release

* **دانلود مستقیم آخرین نسخه (Latest APK):**
  [صفحهٔ آخرین ریلیز / Latest Release](https://github.com/PED1RAM/weathernext-releases/releases/latest)
* **اطلاعات نسخه و چک‌سام رسمی (`version.json`):**
  [`version.json`](https://github.com/PED1RAM/weathernext-releases/releases/latest/download/version.json)

---

## 📲 راهنمای نصب و فعال‌سازی (اندروید)

1. فایل **`WeatherNext.apk`** را از بخش [Releases](https://github.com/PED1RAM/weathernext-releases/releases/latest) دانلود کن.
2. روی فایل دانلودشده بزن؛ اگر اندروید اجازهٔ نصب خواست، گزینهٔ **Install unknown apps (نصب از منابع ناشناس)** را برای مرورگر یا فایل‌منیجر خودت فعال کن و نصب را تکمیل کن.
3. برای استفادهٔ کامل از مدل هوش مصنوعی **Google WeatherNext 3**، همگام‌سازی هشدارهای صبحگاهی/شبانه و پشتیبانی:
   * وارد ربات تلگرام **WeatherNext 3** شو و از دستور `/app` یا دکمهٔ **«🔑 کد فعال‌سازی اپ اندروید»** یک کد یک‌بارمصرف (`WN3-XXXXXX`) بگیر.
   * کد را داخل اپلیکیشن وارد کن تا حسابت متصل شود.
4. اپلیکیشن به‌صورت خودکار وجود آپدیت جدید را از همین مخزن بررسی می‌کند و هنگام انتشار نسخهٔ تازه اطلاع می‌دهد.

---

## 🔐 راستی‌آزمایی اصالت فایل (SHA-256 Verification)

پیش از نصب فایل APK خارج از مارکت، می‌توانی هش **SHA-256** فایل دانلودشده را با مقدار درج‌شده در [`version.json`](https://github.com/PED1RAM/weathernext-releases/releases/latest/download/version.json) مقایسه کنی تا مطمئن شوی فایل دست‌کاری نشده است:

* **در ویندوز (PowerShell):**
  ```powershell
  Get-FileHash .\WeatherNext.apk -Algorithm SHA256
  ```
* **در لینوکس یا مک (Terminal):**
  ```bash
  sha256sum WeatherNext.apk
  # macOS:
  shasum -a 256 WeatherNext.apk
  ```
* **در اندروید (Termux):**
  ```bash
  sha256sum ~/storage/downloads/WeatherNext.apk
  ```

اگر خروجی دقیقاً با فیلد `"sha256"` در `version.json` یکسان باشد، فایل کاملاً اصیل و سالم است.

---

## ⚠️ نکتهٔ مهم برای نصب آپدیت‌ها

تمام نسخه‌های عمومی با کلید امضای یکسان منتشر می‌شوند؛ بنابراین برای آپدیت به نسخهٔ جدید نیازی به حذف نسخهٔ قبلی نیست و فایل جدید مستقیماً روی نسخهٔ فعلی نصب می‌شود (اطلاعات و تنظیماتت حفظ خواهد شد).
