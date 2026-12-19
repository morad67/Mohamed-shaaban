طريقة عمل الـ APK (من غير ما تثبّت حاجة):
1) اعمل حساب مجاني على github.com وأنشئ Repository جديد (Private).
2) ارفع محتويات المجلد ده كلها (مجلد app + مجلد .github + package.json + capacitor.config.json).
   ملحوظة: مجلد .github لازم يترفع بنفس الاسم والمسار.
3) افتح تبويب Actions ← Build APK ← Run workflow.
4) بعد ٥-١٠ دقايق افتح التشغيل الناجح ونزّل bags-app-apk من Artifacts (ملف zip جواه app-debug.apk).
5) انقل الـ APK على الموبايل وثبّته (اسمح بالتثبيت من مصدر غير معروف).

تعديل الابليكشن: عدّل app/index.html وارفعه، والـ APK يتبني تاني لوحده.
