# أبطال القيم – جيل العظماء | النسخة 0.3

حزمة تطوير الواجهة الأمامية، متوافقة مع الهاتف واللوحي والحاسوب.

## الملفات
- `index.html`: الصفحة الرئيسية وواجهة إنشاء البطل.
- `styles.css`: الهوية الخضراء الزمردية والذهبية والتصميم المتجاوب.
- `app.js`: اللغات الثلاث، تحدي اليوم، وحفظ ملف البطل محليًا.

## ميزة إنشاء بطلي
يمكن للمتعلم اختيار اسم ورمز تعبيري ومجالات اهتمام. تُحفظ الاختيارات في التخزين المحلي للمتصفح على الجهاز نفسه، ويُستعاد الملف عند فتح الموقع لاحقًا.

## تحديث GitHub Pages من الهاتف
1. فك ضغط ملف ZIP.
2. افتح مستودع `abtal-alqiyam` على GitHub.
3. استبدل الملفات الثلاثة `index.html` و`styles.css` و`app.js` بالنسخ الموجودة في الحزمة. اترك `README.md` اختياريًا.
4. اضغط **Commit changes**.
5. افتح الموقع وحدّث الصفحة.

إذا كانت الملفات في جذر المستودع، اترك إعداد GitHub Pages كما هو (`main` و`/(root)`).

## حدود النسخة التجريبية
هذه واجهة أولية تعمل دون خادم أو قاعدة بيانات. ملف البطل محفوظ على الجهاز والمتصفح الحالي فقط؛ لا توجد حسابات مستخدمين أو مزامنة بين الأجهزة أو لوحة ولي الأمر أو ذكاء اصطناعي متصل بعد. لا تدخل بيانات شخصية حساسة للأطفال في هذه النسخة.


## v0.4 — Hero journey fix
- The hero form now saves the profile and scrolls to a personalized journey dashboard.
- The first kindness/value challenge awards 10 XP and saves completion locally on the same device/browser.
- Existing profiles are restored and the dashboard is shown on page load.
- This prototype uses browser localStorage; it does not sync across devices or accounts.


## v0.5 — Badges and levels
- Completing “اصنع ابتسامة / Create a smile / Offrir un sourire” awards 10 XP once per hero.
- Unlocks the “صانع الابتسامة / Smile Maker” badge.
- Hero dashboard calculates levels at 50 XP per level and shows badge status.
- Progress remains stored in the same browser/device using localStorage.
- Replace the existing `index.html`, `styles.css`, `app.js`, and `README.md` in the GitHub Pages repository root.


## الإصدار 0.6 — تحدي الصدق
- أضيف تحدٍ تفاعلي ثانٍ: إعادة محفظة مفقودة إلى صاحبها عبر تسليمها إلى المعلم أو المسؤول.
- الإجابة الصحيحة تمنح 15 نقطة خبرة مرة واحدة لكل بطل، وتفتح شارة «حارس الصدق».
- تُحفظ النتيجة على الجهاز نفسه باستخدام التخزين المحلي.
- للحفاظ على تقدم المستخدمين الحاليين، لا تحذفوا بيانات المتصفح أو التخزين المحلي عند تحديث الملفات.


Version 0.7 adds the third interactive challenge, Teamwork (20 XP), and the Team Spirit badge. Existing hero progress is preserved in localStorage.
