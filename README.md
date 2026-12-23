# বর্ণমালা বাংলা ও ইংলিশ কিবোর্ড (Android 11+ / API 30+)

এই প্রজেক্টে রয়েছে সম্পূর্ণ কার্যকর Kotlin `InputMethodService` যা **ফনেটিক**, **জাতীয় (Jatiya/National)** ও **English** কিবোর্ড হিসেবে পুরো Android 11+ ফোনে (WhatsApp, Messenger, SMS, Chrome) কাজ করবে।

## উপায় ১: Android Studio দিয়ে APK তৈরি (পিসিতে)
1. ZIP আনজিপ করে Android Studio-তে **Open** করুন।
2. Gradle sync শেষ হলে **Build → Build Bundle(s) / APK(s) → Build APK(s)** ক্লিক করুন।
3. তৈরি হওয়া `app-debug.apk` ফোনে কপি করে ইনস্টল করুন।

## উপায় ২: পিসি ছাড়াই GitHub Actions দিয়ে APK তৈরি
1. GitHub-এ নতুন একটি রিপোজিটরি খুলে এই ফাইলগুলো আপলোড করুন।
2. **Actions** ট্যাবে গিয়ে **Build Android 11+ APK** রান করুন।
3. বিল্ড শেষ হলে নিচের **Artifacts** থেকে `BornoMala-Keyboard-APK` ডাউনলোড করে ফোনে ইনস্টল করুন!

## ফোনে চালু করার নিয়ম
ইনস্টল করার পর **বর্ণমালা কিবোর্ড** অ্যাপটি খুলে:
1. **১. কিবোর্ড চালু করুন (Enable)** ট্যাপ করে অনুমতি দিন।
2. **২. ডিফল্ট কিবোর্ড হিসেবে বেছে নিন** ট্যাপ করে বর্ণমালা সিলেক্ট করুন।
