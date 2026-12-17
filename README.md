# Umrah ERP - Windows desktop

## طريقة الاستخدام (بالعربي)
1. اعمل Repository جديد على GitHub وارفع محتوى المجلد ده (فك الضغط الأول وارفع الملفات).
2. افتح تبويب **Actions** وانتظر لحد ما يخلص "Build Windows app" (حوالي 3-5 دقايق).
   - لو ما اشتغلش لوحده: Actions ← Build Windows app ← Run workflow.
3. افتح آخر تشغيل ونزّل **UmrahERP-windows** من Artifacts (ملف zip فيه ملفين):
   - `UmrahERP-0.3.0-nsis.exe` ← ملف تثبيت عادي (اختصار على سطح المكتب).
   - `UmrahERP-0.3.0-portable.exe` ← يشتغل مباشرة بدون تثبيت.
4. (اختياري) لعمل Release بلينك تحميل دائم: `git tag v0.3.0 && git push --tags`.

ملاحظة: ويندوز ممكن يعرض تحذير SmartScreen لأن الملف غير موقّع ← "More info" ثم "Run anyway".
البيانات بتتحفظ داخل التطبيق على نفس الجهاز (نسخة احتياطية من شاشة البيانات بشكل دوري).

## Update the app
Replace `app/index.html` with the new HTML build and push; the workflow rebuilds the .exe.

## Run locally
`npm install && npm start`
