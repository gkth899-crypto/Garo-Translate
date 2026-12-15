# Garo Translate — সম্পূর্ণ প্রজেক্ট গাইড (বাংলায়)

এই ফোল্ডারের ভেতরে **Garo Translate** অ্যাপের সম্পূর্ণ সোর্স কোড (Web App, Backend API, Lingam Dictionary ডেটাবেস, Native Android App ও GitHub APK অটো-বিল্ড সিস্টেম) এক জায়গায় পরিষ্কারভাবে সাজানো আছে।

---

## ১. কোন ফোল্ডারে কী কোড আছে?

* **`src/` — Web Frontend (React + TypeScript + Tailwind CSS)**
  * `src/App.tsx` — মূল অ্যাপ নেভিগেশন (Translate, Voice, Camera OCR, Dictionary, Map, History, Privacy & App) এবং অফলাইন/অনলাইন সিঙ্ক সিস্টেম।
  * `src/components/` — সব স্ক্রিনের UI কোড:
    * `TranslateView.tsx` — ৮টি ভাষার অনুবাদ (বাংলা, গারো A'chik/Ha·chik, লিঙ্গম, খাসি, ইংরেজি, হিন্দি, অসমীয়া, নেপালি)।
    * `DictionaryLingamView.tsx` ও `MyLingamDictionaryView.tsx` — ভেরিফায়েড ডিকশনারি, পার্সোনাল লিঙ্গম ডিকশনারি (PIN সুরক্ষা, অফলাইন ড্রাফট ও অটো-সিঙ্ক), গ্রামার ও অ্যাডমিন প্যানেল।
    * `VoiceTranslateView.tsx` — ভয়েস অনুবাদ ও উচ্চারণ।
    * `CameraOcrView.tsx` — ছবি ও ক্যামেরা থেকে লেখা স্ক্যান (OCR)।
    * `MapPlacesView.tsx` — আঞ্চলিক ভাষা হাব ও লোকেশন ম্যাপ।
    * `HistoryFavoritesView.tsx` — অনুবাদের ইতিহাস ও Favorites সংরক্ষণ।
    * `PrivacyAndAndroidView.tsx` — প্রাইভেসি তথ্য, PWA ইনস্টল ও সম্পূর্ণ সোর্স ZIP ডাউনলোড।
  * `src/services/` — অফলাইন অভিধান ক্যাশ, লোকাল সিঙ্ক ও স্পিচ ইউটিলিটি।
  * `src/data/` ও `src/types/` — ভাষার তালিকা ও TypeScript টাইপ।

* **`server.ts`, `server/` এবং `shared/` — Backend API ও Smart Lingam Engine**
  * `server.ts` — Express সার্ভার, Gemini AI অনুবাদ প্রক্সি, OCR, ভয়েস ট্রান্সক্রিপশন, Admin PIN নিরাপত্তা এবং ZIP এক্সপোর্ট API।
  * `server/dictionaryStore.ts`, `server/grammarStore.ts`, `server/personalLingamStore.ts` — ডিকশনারি, গ্রামার ও পার্সোনাল লিঙ্গম ডেটা সংরক্ষণ।
  * `shared/lingamEngine.ts` — ভেরিফায়েড বাংলা-টু-লিঙ্গম অনুবাদ ইঞ্জিন (কোনো বানান বিকৃতি ছাড়া)।

* **`data/` — সংরক্ষিত অভিধান ও অনুবাদ ডেটাবেস**
  * `data/dictionary.json` — আপনার সব **৬৭টি সংরক্ষিত ও ভেরিফায়েড এন্ট্রি** (১৬টি ভেরিফায়েড লিঙ্গম, ২৯টি Translation Memory লিঙ্গম বাক্য, ৩টি ড্রাফট লিঙ্গম, ১২টি গারো, ৭টি খাসি)।
  * `data/lingam-grammar.json` এবং `data/lingam-submissions.json` — গ্রামার নিয়ম ও ব্যবহারকারীর জমা দেওয়া বাক্য।

* **`public/` এবং Root Web ফাইলসমূহ**
  * `index.html`, `package.json`, `vite.config.ts`, `tsconfig.json`, `metadata.json`, `.env.example` — ওয়েব/PWA বিল্ড ও সার্ভার কনফিগারেশন।
  * `public/` — অ্যাপ লোগো, PWA আইকন (`pwa-192x192.png`, `pwa-512x512.png`, `apple-touch-icon.png`)।

* **`android-app/` — সম্পূর্ণ Native Android (Kotlin + Jetpack Compose) অ্যাপ**
  * `android-app/build.gradle.kts`, `settings.gradle.kts`, `gradle.properties` — প্রজেক্ট লেভেল Gradle কনফিগারেশন।
  * `android-app/app/build.gradle.kts`, `app/proguard-rules.pro` — অ্যাপ নির্ভরতা (Compose, ML Kit OCR, Google Maps, OkHttp)।
  * `android-app/app/src/main/AndroidManifest.xml` — ইন্টারনেট, ক্যামেরা, মাইক্রোফোন ও লোকেশন পারমিশন।
  * `android-app/app/src/main/res/mipmap-*` — Android লঞ্চার আইকন।
  * `android-app/app/src/main/java/com/garotranslate/app/`:
    * `MainActivity.kt` — মূল নেভিগেশন (Translate, OCR, Lingam)।
    * `data/TranslationRepository.kt` — অফলাইন ডিকশনারি, Admin PIN যাচাই, পার্সোনাল লিঙ্গম সেভ/এডিট/সিঙ্ক।
    * `ui/TranslateScreen.kt` — অনুবাদ স্ক্রিন, কপি, স্পিক ও পার্সোনাল এন্ট্রি সার্চ।
    * `ui/CameraOcrScreen.kt` — ML Kit ক্যামেরা ও গ্যালারি OCR।
    * `ui/LingamAdminScreen.kt` — পাসওয়ার্ড-সুরক্ষিত My Lingam Dictionary স্ক্রিন।

* **`.github/workflows/main.yml` — স্বয়ংক্রিয় Android APK বিল্ড**
  * GitHub Actions-এ Java 17, Android SDK 35 এবং Gradle 8.9 দিয়ে স্বয়ংক্রিয়ভাবে `app-debug.apk` তৈরি করে (একই সাথে `push` এবং `workflow_dispatch` উভয় ইভেন্টে চলে)।

---

## ২. মোবাইল ফোন দিয়ে কীভাবে GitHub-এ আপলোড করে Android APK তৈরি করবেন?

আপনার কাছে কম্পিউটার বা কোনো পেইড বিলিং কার্ড না থাকলেও শুধু আপনার মোবাইল ফোন দিয়েই সম্পূর্ণ বিনামূল্যে `.apk` ফাইল বানাতে পারবেন:

### ধাপ ১: ZIP ফাইল আনজিপ (Extract) করুন
1. ডাউনলোড করা **`Garo-Translate-Complete-Source.zip`** ফাইলটি ফোনের **Files / File Manager** অ্যাপ দিয়ে খুলুন এবং **Extract** করুন।
2. Extract করলে **`Garo-Translate-Complete-Source`** নামে একটি মূল ফোল্ডার দেখতে পাবেন।

### ধাপ ২: GitHub-এ ফ্রি Private Repository খুলুন
1. মোবাইলের **Chrome** ব্রাউজারে গিয়ে `https://github.com` খুলুন এবং আপনার GitHub অ্যাকাউন্টে লগইন করুন (অ্যাকাউন্ট না থাকলে ফ্রি Sign Up করুন)।
2. উপরের **`+`** আইকনে ট্যাপ করে **New repository** চাপুন।
3. **Repository name** দিন: `garo-translate`
4. প্রাইভেসির জন্য **Private** সিলেক্ট করুন (যাতে শুধু আপনি আপনার কোড দেখতে পান), তারপর **Create repository** চাপুন।

### ধাপ ৩: কোডগুলো GitHub-এ আপলোড করুন
1. নতুন repository পেজে **uploading an existing file** লিংকে ট্যাপ করুন।
2. **`Garo-Translate-Complete-Source`** ফোল্ডারের **ভেতরের** সব ফাইল ও ফোল্ডার (যেমন: `.github`, `android-app`, `src`, `server`, `shared`, `data`, `public`, `package.json`, `server.ts`, `README_BANGLA.md`) repository-র মূল জায়গায় আপলোড করুন।
   * **গুরুত্বপূর্ণ:** খেয়াল রাখবেন যেন `android-app/` ফোল্ডার (যার ভেতরে `build.gradle.kts`, `settings.gradle.kts`, `app/` ইত্যাদি আছে) অবশ্যই GitHub repository-তে আপলোড হয়।
   * **মোবাইল ব্যবহারকারীদের জন্য সহজ উপায়:** ফোনের Chrome-এ অনেকগুলো ফোল্ডার একসাথে সিলেক্ট করতে অসুবিধা হলে, repository-তে সরাসরি **`Garo-Translate-Complete-Source.zip`** ফাইলটি আপলোড করে Commit করুন এবং `.github/workflows/main.yml` ফাইলটি রাখুন — নতুন `main.yml` স্বয়ংক্রিয়ভাবে ZIP ফাইল আনজিপ করে `android-app/build.gradle.kts` খুঁজে APK তৈরি করে দেবে!
3. নিচে **Commit changes** বোতামে চাপুন।

### ধাপ ৪: স্বয়ংক্রিয়ভাবে Android APK বিল্ড করুন
1. আপনার GitHub repository-র উপরের ট্যাবে **Actions** এ যান।
2. বাম পাশে বা তালিকায় **Build Garo Translate Android APK** ওয়ার্কফ্লোটি সিলেক্ট করুন।
3. **Run workflow** → সবুজ **Run workflow** বোতামে চাপুন (অথবা কোড push করলেই অটো শুরু হয়ে যাবে)।

### ধাপ ৫: APK ডাউনলোড ও ফোনে ইনস্টল করুন
1. প্রায় ২–৩ মিনিট অপেক্ষা করুন। বিল্ড সফল হলে নামের পাশে সবুজ টিক চিহ্ন (`✓`) দেখাবে।
2. ওই সফল বিল্ডের ভেতরে ঢুকে একদম নিচে **Artifacts** সেকশনে **`GaroTranslate-debug-apk`** লেখার ওপর ট্যাপ করে ডাউনলোড করুন।
3. ডাউনলোড হওয়া ZIP আনজিপ করলে ভেতরে **`app-debug.apk`** পাবেন।
4. ফোনে `app-debug.apk` ফাইলে ট্যাপ করুন → **Allow from this source** অনুমতি দিন → **Install** চাপুন।

---

## ৩. ঐচ্ছিক: অনলাইন AI সার্ভার ও কম্পিউটার বিল্ড

* **অনলাইন সার্ভার কানেক্ট করতে চাইলে:** Android APK বিল্ড করার আগে `android-app/app/build.gradle.kts` ফাইলের ১৯ নম্বর লাইনে থাকা `API_BASE_URL`-এ আপনার লাইভ সার্ভার লিংক বসাতে পারেন। না বদলালেও অফলাইন অভিধান, ক্যামেরা OCR এবং পার্সোনাল লিঙ্গম ডিকশনারি ফোনে কাজ করবে।
* **কম্পিউটারে Web App চালাতে চাইলে:**
  ```bash
  npm install
  npm run build
  npm start
  ```
* **কম্পিউটারে Android Studio দিয়ে APK বানাতে চাইলে:** Android Studio-তে `android-app` ফোল্ডারটি খুলুন এবং **Build → Build Bundle(s) / APK(s) → Build APK(s)** চাপুন।
