Kazi Shanto Time Card - Android APK Build Project

এই ZIP-এ Android Studio/ GitHub Actions দিয়ে APK তৈরির প্রজেক্ট আছে।

GitHub-এ ব্যবহার:
1. Repository-তে এই ZIP-এর ভেতরের সব ফাইল ও ফোল্ডার upload করুন (ZIP ফাইলটি নিজে নয়)।
2. আগের HTML/ফাইলের সঙ্গে একই নামের ফাইল থাকলে নতুন ফাইল দিয়ে replace করুন।
3. Commit changes করুন।
4. Actions ট্যাবে Build Android APK workflow চালু হবে।
5. সফল হলে workflow run-এর Artifacts থেকে Kazi-Shanto-Time-Card-APK ডাউনলোড করুন।
6. ZIP artifact extract করে app-debug.apk ফোনে ইনস্টল করুন।

নোট: এটি debug APK; Play Store-এ প্রকাশ করার প্রয়োজন নেই। Firebase ব্যবহারের জন্য Firebase Console-এ Android app package name com.kazishanto.timecard যোগ/অনুমোদন এবং Authentication/Firestore rules ঠিক থাকতে হবে।
