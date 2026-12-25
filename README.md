# saydalyti-data

Public JSON data repository read by the **Saydalyti** mobile app. It contains only the JSON data required at runtime — no app code, images, or extraction tools.

## Structure

```text
cities.json
schedules/{cityId}/{YYYY-MM}.json
```

Each month file contains the days of that month, and each day can list more than one on-call pharmacy.

---

## عن المستودع

مستودع البيانات العام الذي يقرأه تطبيق صيدليتي. لا يحتوي على كود التطبيق ولا
على صور أو أدوات استخراج؛ يحتوي فقط على JSON المطلوب للتشغيل.

### البنية

```text
cities.json
schedules/{cityId}/{YYYY-MM}.json
```

كل ملف شهر يحتوي أيام الشهر، ويمكن أن يحتوي اليوم على أكثر من صيدلية مناوبة.

### سير العمل الشهري

تتم قراءة صورة الجدول بواسطة AI، ثم تُراجع النتائج يدويًا. بعد
التأكد من الأسماء والأرقام، يُحدّث ملف الشهر ويُرفع إلى فرع `main`. التطبيق
يجلب التحديثات من GitHub مباشرة ولا يحتاج إلى إعادة بناء.

### الرابط الذي يستخدمه التطبيق

هذا التطبيق يستخدم GitHub API كمسار أساسي، مع jsDelivr وGitHub Raw كمسارات احتياطية.
