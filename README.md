# ورد القرآن: استخراج ملف APK

## الطريقة 1: Android Studio
1. ثبّت Android Studio وافتح فولدر QuranWird.
2. انتظر انتهاء المزامنة (تحتاج إنترنت).
3. Build ثم Build APK(s).
4. الملف في: app/build/outputs/apk/debug/app-debug.apk

## الطريقة 2: GitHub (بدون تثبيت برامج)
1. أنشئ مستودعًا جديدًا في github.com.
2. ارفع محتويات فولدر QuranWird (وليس الفولدر نفسه) من Add file ثم Upload files.
3. من Add file ثم Create new file اكتب الاسم: .github/workflows/build.yml
   والصق محتوى ملف build.yml ثم احفظ (Commit).
   (تخطَّ هذه الخطوة لو الملف اترفع بالفعل.)
4. افتح تبويب Actions وانتظر علامة النجاح الخضراء.
5. افتح التشغيل الناجح ونزّل QuranWird-apk من Artifacts، وفك ضغطه.
