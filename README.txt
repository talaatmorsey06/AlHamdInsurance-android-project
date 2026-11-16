تطبيق أندرويد — الحمد للتأمين العام
===================================

طريقة الحصول على ملف APK:
1) ثبّت Android Studio (الإصدار الحديث) من developer.android.com/studio
2) افتح البرنامج ثم File > Open واختر المجلد الذي فك ضغطه من هذا الملف (AlHamdInsurance)
3) انتظر انتهاء Gradle Sync (يحتاج إنترنت أول مرة)
4) للتجربة: وصّل هاتفك (تفعيل USB debugging) أو شغّل محاكي ثم اضغط Run
5) لملف APK: Build > Build Bundle(s) / APK(s) > Build APK(s)
   سيظهر في: app/build/outputs/apk/debug/app-debug.apk
6) للنشر على Google Play: Build > Generate Signed Bundle / APK ثم اختر Android App Bundle

ملفات الموقع (index.html / script.js / style.css) موجودة في:
   app/src/main/assets/
وأي تعديل عليها يظهر في التطبيق بعد إعادة البناء.

ملاحظات:
- الحد الأدنى للأندرويد: 10 (API 29).
- البيانات تُحفظ داخل التطبيق نفسه (localStorage/IndexedDB) ولا تتشارك مع المتصفح.
- تنزيل ملفات Excel يُحفظ في مجلد التنزيلات، والطباعة تفتح واجهة الطباعة / حفظ PDF في أندرويد.
