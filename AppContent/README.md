# مسابقات إسلامية وأذكار وأدعية بـ 13 لغة

محتوى مفتوح لمن أراد استخدامه في تطبيق أو موقع: **3509 أسئلة** في سبعة أقسام، و**338 ذكرًا ودعاءً**، بالعربية واثنتي عشرة لغة أخرى.
*(English below)*

## الملفات

| الملف | المحتوى |
|---|---|
| `v1/quiz/ar/<القسم>.json` | الأسئلة العربية مع رقم الإجابة الصحيحة |
| `v1/quiz/<اللغة>/<القسم>.json` | ترجمة الأسئلة نفسها بالترتيب نفسه |
| `v1/azkar/ar.json` | الأذكار والأدعية العربية بأقسامها وعدد التكرار |
| `v1/azkar/<اللغة>.json` | ترجمتها بالترتيب نفسه |
| `v1/index.json` | رقم مراجعة كل ملف، وتصحيحات الأسئلة |

**الأقسام:** `anbiaa` الأنبياء، `fekh` الفقه، `general` معلومات عامة، `hadith` الحديث، `quran` القرآن، `sahaba` الصحابة، `sera` السيرة. كل قسم 50 مستوى.

**اللغات:** `ar` العربية، `en` الإنجليزية، `tr` التركية، `ur` الأردية، `fr` الفرنسية، `id` الإندونيسية، `ms` الماليزية، `ru` الروسية، `de` الألمانية، `fa` الفارسية، `bn` البنغالية، `hi` الهندية، `zh` الصينية.

## الأسئلة العربية

```json
{ "1": [ ["نص السؤال", ["خيار", "خيار", "خيار", "خيار"], 2], ... ], "2": [ ... ] }
```

المفتاح رقم المستوى، والرقم الأخير موضع الإجابة الصحيحة **بدءًا من الصفر**. النص العربي مراجَع ومصحَّح، فاستخدم المستويات مباشرة ولا حاجة إلى `new` ولا إلى `quizFixes`.

## الأسئلة المترجمة

```json
{ "1": [ ["question", ["a", "b", "c", "d"]], ... ],
  "new": { "1/3": ["question", ["a", "b", "c", "d"], 1] } }
```

رقم السؤال هو `القسم/المستوى/الموضع` والموضع يبدأ من الصفر. لعرض سؤال مترجم:

1. إن وُجد `المستوى/الموضع` في `new` فاستخدمه بإجابته: هو سؤال صُحِّح أو استُبدل.
2. وإلا إن كان له بديل في `new` بالملف العربي فلا تعرضه: هو سؤال لا يصلح إلا بالعربية.
3. وإلا فاستخدم نص المستوى، والإجابة من الملف العربي في الموضع نفسه.

## الأذكار

```json
{ "categories": { "أذكار الصباح": "Morning adhkar" },
  "items": [ ["الذكر", "الفضل", "المصدر"], ... ],
  "meta": [ ["أذكار الصباح", "3"], ... ] }
```

`meta` في الملف العربي وحده: القسم وعدد التكرار لكل عنصر في `items` بالترتيب نفسه.

## ملاحظات

- الترجمة أُعدّت بمساعدة الذكاء الاصطناعي ورُوجعت مرتين، وترجمة معاني القرآن والأحاديث لا تغني عن الأصل العربي.
- من وجد خطأ فليفتح Issue ويذكر رقم السؤال.

---

# Islamic quizzes, adhkar and supplications in 13 languages

Translations were prepared with AI assistance and read twice. 3,509 quiz questions in seven categories (50 levels each) and 338 adhkar, free to use in any app or website.

- `v1/quiz/ar/<category>.json`: `{"<level>": [[question, [4 options], rightIndex], ...]}`; `rightIndex` starts at 0. The Arabic text is already corrected: use the levels as they are.
- `v1/quiz/<lang>/<category>.json`: `{"<level>": [[question, [options]], ...], "new": {"<level>/<position>": [question, [options], rightIndex]}}`, same order as Arabic.
- `v1/azkar/<lang>.json`: `categories` (Arabic name to translation) and `items` (`[text, virtue, source]`). `ar.json` also has `meta` (`[category, repeat count]`) for each item.

To show a translated question: use the entry in `new` if there is one; if only the Arabic file has it in `new`, skip the question (it makes sense only in Arabic); otherwise take the text from the level and the right answer from the Arabic file at the same place.

Found a mistake? Please open an issue with the question id (`category/level/position`).
