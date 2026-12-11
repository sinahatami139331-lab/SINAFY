# SINAFY 0.8.4 | Landscape & Vehicle Update

- سه دکمه ثابت و افقی پایین صفحه: نقشه، راهنما، تنظیمات.
- رابط کاربری مناسب‌تر برای نمایش افقی موبایل.
- پیام راهنمای چرخاندن گوشی هنگام حالت عمودی.
- مدل موتورسیکلت سه‌بعدی با باک، موتور، اگزوز، چرخ‌ها، ترمز، چراغ، آینه و فرمان متحرک.
- ساخت APK با Java 21 و تنظیم اجباری Android Activity روی landscape در GitHub Actions.

## جایگزینی در GitHub
محتویات این پوشه را در ریشه مخزن قبلی آپلود کن و گزینه Commit changes را انتخاب کن. در صورت پرسش، Replace files را تأیید کن. سپس Actions را اجرا کن.

## فایل‌ها
- `index.html`: نسخه بازی برای GitHub Pages.
- `www/index.html`: فایل وبی که داخل APK قرار می‌گیرد.
- `.github/workflows/android-apk.yml`: ساخت خودکار APK افقی.
- `capacitor.config.json` و `package.json`: تنظیمات Capacitor.

این پروژه هنوز باید روی گوشی واقعی آزمایش شود.
