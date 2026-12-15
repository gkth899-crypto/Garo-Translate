# Garo Translate — Android APK Build & Source Guide

এই প্রজেক্ট ZIP-এর ভেতরে আপনার সম্পূর্ণ Web/PWA অ্যাপ (React, TypeScript, CSS, HTML, Express API, ৬৭টি ভেরিফায়েড ও ড্রাফট ডিকশনারি এন্ট্রি) এবং সম্পূর্ণ Native Android প্রজেক্ট (`/android-app/`) সংরক্ষিত আছে।

---

## ১. ZIP ফাইলের ভেতরে কী কী আছে?
* `src/` — সম্পূর্ণ React, TypeScript, Tailwind CSS, Translate, Voice, OCR, Dictionary, My Lingam Dictionary, Map, History এবং Favorites কোড
* `server.ts`, `server/`, `shared/` — Backend Express API, Smart Bengali-to-Lingam Engine, Gemini AI Proxy, Admin PIN & Personal Sync API
* `data/` — `dictionary.json` (সব ৬৭টি সংরক্ষিত ডিকশনারি এন্ট্রি), `lingam-grammar.json`, `lingam-submissions.json`
* `android-app/` — সম্পূর্ণ Kotlin ও Jetpack Compose সোর্স কোড, `AndroidManifest.xml`, `build.gradle.kts`, `settings.gradle.kts`, `gradle.properties`, `proguard-rules.pro`, এবং অ্যাপ আইকন (`res/mipmap-*`)
* `.github/workflows/build-android-apk.yml` — ফ্রি GitHub Actions অটো-বিল্ড স্ক্রিপ্ট

---

## ২. কম্পিউটার ছাড়াই শুধু ফোন থেকে ফ্রি APK তৈরি (GitHub Actions)
আপনার কাছে কম্পিউটার বা Visa/Mastercard না থাকলেও বিনামূল্যে অফিসিয়াল Android APK বানাতে পারবেন:

1. **GitHub অ্যাকাউন্ট খুলুন:** আপনার Vivo ফোনের Chrome-এ `https://github.com` খুলে ফ্রি অ্যাকাউন্টে সাইন ইন করুন।
2. **নতুন Private Repository তৈরি করুন:** **New repository** চাপুন → নাম দিন `garo-translate` → **Private** সিলেক্ট করুন (যাতে শুধু আপনি দেখতে পান) → **Create repository**।
3. **ZIP ফাইল আনজিপ ও আপলোড করুন:**
   * ফোনের **Files / File Manager** অ্যাপ দিয়ে `garo-translate-full-source.zip` ফাইলটি Extract করুন।
   * GitHub repository পেজে **uploading an existing file** বা মোবাইল GitHub/Termux দিয়ে ফাইলগুলো আপলোড করুন (অবশ্যই `.github/workflows/build-android-apk.yml` এবং `android-app/` ফোল্ডারসহ)।
   * *(ঐচ্ছিক — অনলাইন সার্ভার কানেক্ট করতে চাইলে)* `android-app/app/build.gradle.kts` ফাইলের `API_BASE_URL` লাইনে আপনার লাইভ সার্ভার URL বসিয়ে নিন; না বদলালেও অফলাইন ডিকশনারি, OCR ও পার্সোনাল লিঙ্গম এন্ট্রি কাজ করবে।
4. **APK বিল্ড চালান:** GitHub repository-এর **Actions** ট্যাবে যান → **Build Android Debug APK** সিলেক্ট করুন → **Run workflow** চাপুন।
5. **APK ডাউনলোড ও Vivo ফোনে ইনস্টল করুন:**
   * ২–৩ মিনিট পর বিল্ড সবুজ টিক (`✓`) হলে পেজের নিচে **Artifacts → GaroTranslate-debug-apk** ট্যাপ করে `app-debug.apk` ডাউনলোড ও আনজিপ করুন।
   * Vivo ফোনে `app-debug.apk` ট্যাপ করুন → **Settings → Allow from this source** চালু করে ইনস্টল করুন।

---

## ৩. কম্পিউটারে Android Studio দিয়ে APK তৈরি (ঐচ্ছিক)
1. **Android Studio** ইনস্টল করে **Open** চাপুন এবং `garo-translate-full-source/android-app` ফোল্ডারটি খুলুন।
2. Gradle Sync শেষ হলে মেনু থেকে **Build → Build Bundle(s) / APK(s) → Build APK(s)** (অথবা **Generate Signed Bundle / APK**) চাপুন।
3. তৈরি হওয়া APK পাবেন: `android-app/app/build/outputs/apk/debug/app-debug.apk`।
4. অথবা টার্মিনালে চালাতে পারেন:
   ```bash
   cd android-app
   gradle :app:assembleDebug
   ```
