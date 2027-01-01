<div dir="rtl" align="center">

# تعريب The Scouring — ذا سكاورينغ

تعريب عربي كامل لِـ **The Scouring** (Steam AppID 3338950): القوائم والإعدادات والقصة والحوارات والرسائل بالعربية، مع تشكيل عربي وترتيب بصري (RTL) داخل واجهة اللعبة.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/The-Scouring-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.0.0**](https://github.com/yumorgan34-netizen/The-Scouring-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/The-Scouring-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/The-Scouring-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## عن التعريب

**The Scouring** لعبة على محرك Scouring Engine الخاص (native). يعرّب هذا المشروع 1,369 نصًا من أصل 1,371 إلى العربية الفصحى: القوائم والإعدادات والأبطال والتلميحات والدروس والرسائل.

| | |
|---|---|
| **اللعبة** | The Scouring |
| **المعرّف على Steam** | [3338950](https://store.steampowered.com/app/3338950) |
| **المنصة** | Steam · Windows |
| **المحرك** | Scouring Engine 20210520 (native) |
| **الإصدار** | v1.0.0 — 2026-12-31 |
| **نصوص معرّبة** | 1,369 من 1,369 نصًا قابلاً للترجمة (1,371 إجمالي الوحدات) |
| **حزمة التعريب الداخلية** | 187.1 م.ب (196,160,390 بايت) |
| **صيغة التوزيع** | لانشر مستقل `TheScouringArabic.exe` + حزمة ZIP |

## ما الذي يشمله

- القوائم والإعدادات وأسماء الأبطال والتلميحات والدروس ورسائل اللعب.
- **كتابة بصرية للمحرك:** المحرك يرسم النصوص LTR بلا تشكيل أو BiDi، لذلك يكتب التعريب العربية البصرية المشكّلة (Presentation Forms-B) بترميز UTF-16LE في جداول `strings/*.csv` داخل `Media.zip` (`strings/en`، `strings/extra.csv`، وكل مجلدات اللغات الموجودة) — 7,930 صفًا و1,369 نصًا.
- **خطوط عربية:** تستبدل 8 خطوط واجهة/عناوين بخطي **Tahoma** (`arialbd.ttf`، `haetten.ttf`) و**Amiri-Bold** (`briberra.ttf`، `darcy.ttf`، `nozhik.otf`، `nozhik2.otf`، `titling.ttf`، `titling2.ttf`) مع نسخة احتياطية، ويُترك `noto_cjk.ttf` كما هو.
- **لانشر عربي مستقل:** يكتشف نسخة Steam تلقائيًا، يتحقق من ملفات الحزمة، يأخذ نسخة احتياطية، يثبّت التعريب، ويزيله بضغطة.
- لا يلمس ملفات الحفظ أو تقدم اللاعب، ولا يحتاج Python ولا اتصالًا بالإنترنت.

## قبل التثبيت

- نسخة أصلية من **The Scouring** على Steam (رقم اللعبة 3338950) — Windows.
- إغلاق اللعبة تمامًا قبل التثبيت أو الإزالة.
- ملفات اللعبة الأصلية يجب أن تكون غير معدّلة. إن جرّبت تعريبًا قديمًا فأزله أولًا.

## التثبيت

1. نزّل الحزمة `The_Scouring_ar_v1.0.0.zip` وفك ضغطها في مجلد فارغ.
2. شغّل `TheScouringArabic.exe`.
3. تأكّد من مجلد اللعبة (يُكتشف تلقائيًا من Steam عادةً)، وإن لم يظهر اضغط **«استعراض»**.
4. اضغط **«ثبّت التعريب»**، ثم افتح اللعبة واستمتع بالعربية.

### بديل بسطر الأوامر

```bat
TheScouringArabic.exe --check     --game "مسار مجلد اللعبة"
TheScouringArabic.exe --install   --game "مسار مجلد اللعبة"
TheScouringArabic.exe --uninstall --game "مسار مجلد اللعبة"
```

## الإزالة والاستعادة

- من اللانشر: اضغط **«أزل التعريب»** — يعيد اللعبة إلى حالتها الأصلية من النسخة الاحتياطية.
- أو Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**.

## التحقق من الحزمة

```bat
certutil -hashfile The_Scouring_ar_v1.0.0.zip SHA256
```

البصمة في `SHA256SUMS.txt`: `1e0cd1a49be0cceab5b9772f22877e2ab30101ee8bc17ca5e9df8e04e83aa198`

## ملاحظات

- أغلق اللعبة تمامًا قبل التثبيت أو الإزالة.
- النطاق هو نصوص اللعبة فقط (جداول `strings/*.csv`)؛ ملفات الصوت والفيديو (`*.bik`) وسكربتات `*.lua` ليست ضمن التعريب.
- بعد أي تحديث للعبة من Steam قد تتغيّر ملفاتها؛ أعد تثبيت الحزمة أو حدّثها عند الحاجة.
- اللانشر لا يحتاج Python ولا اتصالًا بالإنترنت، ولا يرسل أي بيانات.
- الترجمة غير رسمية، أُعدّت لهذه اللعبة وحدها؛ وأي تحديث من المطوّر قد يحتاج نسخة جديدة.

## الحقوق

- **اللعبة:** The Scouring — جميع الحقوق لأصحابها ومطوّريها وناشريها.
- **التعريب والقناة:** The Missing Level — ألعبني بالعربي.
- **التوزيع:** مجاني، ويُمنع بيعه أو الانتفاع منه ماديًا.

التفاصيل الكاملة في [NOTICE.md](NOTICE.md).

</div>

---

## English

An Arabic localization for **The Scouring** (Steam AppID 3338950, Windows, Scouring Engine native): menus, settings, heroes, tips, tutorials and in-game messages — 1,369 of 1,369 translatable strings (1,371 units total) translated into Modern Standard Arabic. Because the engine renders text left-to-right without shaping or BiDi, the patch writes visually shaped Arabic (Presentation Forms-B, UTF-16LE) into the `strings/*.csv` tables inside `Media.zip` (`strings/en`, `strings/extra.csv` and every existing locale folder — 7,930 rows), and replaces 8 UI/title fonts with Tahoma and Amiri-Bold while keeping backups. A standalone Arabic launcher (`TheScouringArabic.exe`) detects the Steam install, backs up, installs, verifies and removes the patch. No save files are touched; no Python or network connection is required. Unofficial fan localization by The Missing Level. All game assets and names belong to their owners.
