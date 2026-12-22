# Priyo Golpo — Android Studio প্রোজেক্ট (priyogolpo.com)

## কীভাবে APK তৈরি করবেন (Android Studio)
1. এই `.zip` ফাইলটি আপনার কম্পিউটারে **Extract (Unzip)** করুন।
2. **Android Studio** ওপেন করে **Open** বাটনে ক্লিক করুন এবং `PriyoGolpo` ফোল্ডারটি সিলেক্ট করুন।
3. নিচে Gradle Sync শেষ হওয়া পর্যন্ত ২–৩ মিনিট অপেক্ষা করুন (ইন্টারনেট চালু রাখবেন)।
4. উপরের মেনু থেকে ক্লিক করুন:
   **Build → Build Bundle(s) / APK(s) → Build APK(s)**
5. বিল্ড শেষ হলে ডানদিকে নিচে নোটিফিকেশনে **locate** লেখায় ক্লিক করলেই `app-debug.apk` ফাইলটি পেয়ে যাবেন।
6. এই `.apk` ফাইলটি রিনেম করে `PriyoGolpo.apk` নামে আপনার ওয়েবসাইটে আপলোড করে ডাউনলোড লিংক দিয়ে দিন।

> **টিপস:** প্রোডাকশন/সাইটে পাবলিক ডাউনলোডের জন্য **Build → Generate Signed Bundle / APK → APK** ব্যবহার করে নিজের একটি `.jks` keystore বানিয়ে সাইন করে নিলে সবচেয়ে ভালো হয় (তাতে পরবর্তীতে আপডেট দিলে ইউজারদের আগের অ্যাপ আনইনস্টল করতে হয় না)।

## অ্যাপের লোগো কীভাবে বদলাবেন
1. Android Studio-তে বাম পাশে `app` ফোল্ডারে রাইট-ক্লিক করুন।
2. **New → Image Asset** সিলেক্ট করুন।
3. **Path**-এ আপনার `Priyo Golpo`-এর লোগো (PNG) সিলেক্ট করে **Next → Finish** দিন।

## Google Login সংক্রান্ত জরুরি নোট (`403: disallowed_useragent`)
Android WebView-তে Google মাঝে মাঝে নিরাপত্তা কারণে লগইন ব্লক করতে পারে।
- এই প্রোজেক্টে WebView User-Agent ক্লিন করা ও Popup উইন্ডো সাপোর্ট যোগ করা হয়েছে।
- **তবুও যদি Google Login-এ `403: disallowed_useragent` এরর আসে**, তাহলে সবচেয়ে নিরাপদ সমাধান হলো সাইটে **TWA (Trusted Web Activity)** ব্যবহার করা (যেমন `PWABuilder` দিয়ে বানানো APK, অথবা Android Studio-তে Chrome Custom Tab/TWA)। TWA সরাসরি ফোনের Chrome ব্রাউজার ব্যবহার করে, তাই Google Login ১০০% কাজ করে।
