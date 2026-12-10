# SINAFY 0.8.3 | اصلاح حرکت، نقشه ایران، وب و اندروید

این مخزن شامل نسخه وب و پوسته اندروید بازی SINAFY است.

## تغییرات نسخه 0.8.3
- بازیابی خودکار موقعیت بازیکن در صورتی که مختصات ذخیره‌شده از نقشه قبلی بیرون باشد یا داخل مانع قرار گرفته باشد.
- انتخاب نقطه شروع امن و اصلاح دکمه شروع دوباره.
- بهبود کنترل لمسی با Pointer Events و Touch Events، بزرگ‌ترشدن سطح دکمه‌ها، حرکت با یک ضربه کوتاه و جلوگیری از گیرکردن کلید حرکت هنگام خروج از بازی.
- قرارگرفتن کلیدهای لمسی در لایه بالاتر رابط کاربری موبایل.
- بهبود برخورد خودرو و پیاده‌رو با امکان سرخوردن در امتداد محور آزاد به‌جای توقف کامل کنار موانع.
- حفظ نقشه ۳۱ استان، شهرها و مسیرهای اصلی نمایشی نسخه قبل.

## منابع نقشه و مجوز
- مرز استان‌ها: داده GeoJSON پروژه Iran-geojson-map-boundaries، استخراج‌شده از OpenStreetMap.
- مجوز داده مرزها: ODbL؛ در نقشه عبارت `© OpenStreetMap contributors` نمایش داده می‌شود.
- نشانی داده مرزها در زمان اجرا: `https://raw.githubusercontent.com/ssepehrnoush/Iran-geojson-map-boundaries/master/ir_states_boundaries_coordinates.geojson`

**محدودیت مهم:** جاده‌های بین شهرها در این نسخه مسیرهای اصلیِ شماتیک برای گیم‌پلی هستند، نه همه خطوط جاده‌ای دقیق OpenStreetMap.

## اجرای سایت با GitHub Pages
1. یک مخزن جدید در GitHub بساز.
2. فایل‌ها و پوشه‌های این پروژه را در شاخه `main` بارگذاری کن.
3. وارد `Settings > Pages` شو.
4. گزینه Deploy from a branch را انتخاب کن.
5. شاخه `main` و پوشه `/(root)` را انتخاب و Save کن.

## ساخت APK اندروید
برای ساخت APK به Node.js 20، Java 17 و Android SDK/Android Studio نیاز است.

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

در Android Studio از منوی Build گزینه Build APK(s) را اجرا کن. مسیر APK آزمایشی:

`android/app/build/outputs/apk/debug/app-debug.apk`

## انتشار خودکار APK در GitHub
Workflow در مسیر `.github/workflows/android-apk.yml` قرار دارد. از بخش Actions می‌توان Run workflow را اجرا کرد و APK را از Artifacts گرفت. برای ساخت GitHub Release نیز tag نسخه بساز:

```bash
git tag v0.8.3
git push origin v0.8.3
```

## اتصال اینترنت
نسخه فعلی برای بارگذاری اولیه به اینترنت نیاز دارد: کتابخانه Three.js از CDN و مرز استان‌ها از فایل GeoJSON عمومی دریافت می‌شود. اگر دریافت مرزها ناموفق باشد، نقشه تقریبی پشتیبان نمایش داده می‌شود.

## نکته آزمایش
نحو JavaScript با Node.js بررسی شده است؛ برای تأیید نهایی باید بازی روی گوشی واقعی و مرورگر هدف اجرا و آزمایش شود.
