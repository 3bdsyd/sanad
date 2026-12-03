# معرّف iOS وتسليم الرفع — 3 ديسمبر 2026

- Bundle ID الجديد: `com.jobsnad.snad.ios`.
- Android بقي `com.jobsnad.snad`.
- Firebase: `snd-project-8794b`، مع إعدادات FlutterFire المولدة في المصدر. Firebase iOS App ID: `1:377548025897:ios:6ea1850a43a9c4f46bac38`.
- تسجيل Firebase لا يحجز المعرّف لدى Apple. سجله Explicit App ID في حساب Apple Developer المدفوع، وأنشئ تطبيق App Store Connect بالمعرّف نفسه.
- اختر فريق النشر المدفوع في Xcode لكل إعدادات الأرشفة. تغييرات الفريق المحلية للتجربة ليست إعداد متجر معتمداً.
- النسخة الحالية بلا تسجيل دخول؛ لا تفعّل Apple Sign In لمجرد وجود entitlement تاريخي أو SDK سابق. راجع capabilities المطلوبة فعلياً عند الأرشفة.

## رسالة لمسؤول الرفع

استخدم أحدث main من GitHub. معرّف الآيفون `com.jobsnad.snad.ios` وسجله بحسابك المدفوع، ثم اختر نفس المعرّف في App Store Connect وRunner. إعدادات Firebase الجديدة موجودة بالمصدر. للإشعارات فعّل Push Notifications وBackground Modes / Remote notifications وارفع APNs key إلى تطبيق iOS الجديد في Firebase؛ لا ترسل المفتاح إلى Git.

للديب لينك فعّل Associated Domains للـApp ID الجديد وأبقِ:

```
applinks:jobsnad.com
applinks:www.jobsnad.com
```

أرسل Team ID الحقيقي لفريق النشر، وتحقق من application-identifier / App ID Prefix في provisioning. ملف AASA المحضر في `web/.well-known/apple-app-site-association` يستخدم مؤقتاً فريق الإنتاج السابق `UY8ST73K5R`؛ إذا فريقك مختلف استبدل البادئة بالقيمة الصحيحة قبل نشر الملف.

على مسؤول الموقع رفع AASA بلا امتداد إلى `https://jobsnad.com/.well-known/apple-app-site-association` وإلى نفس المسار على www، برد 200 وContent-Type application/json وبدون redirects أو مصادقة. appID يجب أن يطابق البادئة ومعرّف التطبيق الموقّع تماماً. المسار `/jobs/*` يفتح تفاصيل الفرصة، مثال `https://jobsnad.com/jobs/2329`. بعد النشر اختبر من رابط في Notes أو Messages على آيفون فعلي مثبت عليه TestFlight؛ اختبر أيضاً cold start والرجوع، وفتح الموقع عند غياب التطبيق.

ملف الموقع محضر في Git فقط؛ لم يُرفع للاستضافة ضمن هذه المهمة. Firebase Dynamic Links غير مستخدم؛ الربط Universal Links مباشر مع موقع سند. لم يُبنَ Android أو iOS ولم يُرفع إصدار متجر ضمن هذه المهمة.
