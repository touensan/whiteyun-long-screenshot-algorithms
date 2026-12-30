# WhiteYun Long Screenshot: خوارزمية دمج اللقطات الطويلة

هذا مستودع مستقل يشرح تحويل سلسلة من لقطات الشاشة أثناء التمرير إلى صورة طويلة موثوقة. كود تطبيق Android موجود منفصلًا في [`touensan/whiteyun-screenshot`](https://github.com/touensan/whiteyun-screenshot).

المرجع التقني، مع المعادلات والشفرة الكاذبة، في [`docs/algorithm.md`](docs/algorithm.md). الملخصان: [中文](README.md) و[English](README.en.md).

## المبدأ

**الدليل البصري هو الأساس؛ أحداث التمرير مجرد معلومة أولية. عند الغموض لا نخمن، بل نطلب مراجعة يدوية.**

يكتشف المسار الحواف الثابتة، ويبحث عن التداخل من البحث الخشن إلى دقة البكسل، ويجمع الدرجة البصرية مع توافق الكتل، ويستخدم وسيط آخر 3–5 وصلات مؤكدة لمعالجة المحتوى المتكرر، ثم يختار وصلة لا تقطع النص ويكتب الناتج في ملف مؤقت يتم التحقق منه قبل النشر. نطاق إعادة البحث حول المسار يقارب ±48 بكسل.

نرحب بتجارب الارتباط الطوري، والتدفق البصري، وOCR، ومسارات Top-K/Viterbi، وتسريع GPU/WebAssembly، والترجمات. استخدم لقطات اصطناعية أو منزوعة الهوية، ولا ترفع محادثات أو إشعارات خاصة.

لغات أخرى: [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Bahasa Indonesia](README.id.md)

ملاحظات · [wsygxb@qq.com](mailto:wsygxb@qq.com)

<details>
<summary>WeChat</summary>

<img src="docs/contact/wechat-feedback.jpg" width="240" alt="رمز QR لحساب WeChat">

</details>
