<div dir="rtl">

<div align="center">

# بيانات تطبيقات القرآن

**بيانات مفتوحة لتطبيقات القرآن والحديث والأذكار: ملفات JSON وصور صفحات المصحف وأذكار مسموعة.**

[English](README.md) · **العربية**

<img src="quran_images_new_2/3.png" alt="صفحة ٣ من المصحف بإطار بني" width="230">&nbsp;&nbsp;<img src="quran_images_new/image_Page3.png" alt="صفحة ٣ من المصحف بإطار أخضر" width="230">

</div>

يمكن تنزيل كل ملف وحده عبر HTTPS، بلا مفتاح ولا تسجيل ولا خادم.

## المحتويات

| البيانات | ما تضمّه | المجلد أو الملف | الحجم |
|---|---|---|---|
| نص القرآن | 114 سورة، لكل سورة ملف | `Quran Suras/` | 1.5 MB |
| بيانات المصحف | السور والأجزاء والصفحات والأرباع والمنازل والركوعات والسجدات | `quran_metadata/` | < 1 MB |
| صور المصحف | ثلاث مجموعات من صور الصفحات (PNG) | `quran_images*/` | من 42 إلى 297 MB للمجموعة |
| التفاسير والتراجم | 39 كتابًا، آية آية | `Tafaseer/` | 219 MB |
| تراجم QuranEnc | 10 تراجم مع حواشيها | `Tafaseer/quranenc/` | 5 MB |
| كتب الحديث | 9 كتب، 62,169 سجلًّا | `Hadith Books Json/` | 221 MB |
| شروح الأحاديث | من HadeethEnc بتسع لغات | `AppContent/v1/sharh/` | 10 MB |
| المسابقات | 3509 أسئلة بـ 13 لغة | `AppContent/v1/quiz/` | |
| الأذكار المترجمة | 338 ذكرًا ودعاءً بـ 13 لغة | `AppContent/v1/azkar/` | |
| الأذكار المسموعة | مقاطع MP3 بأصوات ثلاثة قرّاء | `AppContent/v1/audio/azkar/` | 44 MB |
| الأذكار والأسماء | 337 ذكرًا، وأسماء الله الحسنى، وأسماء النبي ﷺ | `*.json` | < 1 MB |

## البداية السريعة

رابط أي ملف هو هذا العنوان يليه مسار الملف (تُكتب المسافة `%20`):

<div dir="ltr">

```text
https://raw.githubusercontent.com/Mohamed-Nagdy/Quran-App-Data/main/
```

```python
import json, urllib.request

BASE = "https://raw.githubusercontent.com/Mohamed-Nagdy/Quran-App-Data/main/"

with urllib.request.urlopen(BASE + "Tafaseer/ar_muyassar.json") as r:
    ayat = json.load(r)

print(len(ayat))        # 6236
print(ayat[0]["text"])
```

</div>

حجم المستودع كله كبير (نحو 1.5 GB). لتنزيل ما تحتاجه فقط:

<div dir="ltr">

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/Mohamed-Nagdy/Quran-App-Data
cd Quran-App-Data
git sparse-checkout set AppContent quran_metadata
```

</div>

## نص القرآن وبياناته

- `Quran Suras/surah_1.json` إلى `surah_114.json`: الحقول `index` و`name` و`verse` و`count` و`juz`. وفي 112 سورة تُحفظ البسملة باسم `verse_0`.
- [`quran_metadata/`](quran_metadata/README.md): السور والأجزاء والصفحات والأرباع (240) والمنازل (7) والركوعات (556) والسجدات (15). بعضها مأخوذ من [بيانات تنزيل](http://tanzil.net/docs/quran_data).

## صور المصحف

| المجلد | أسماء الملفات | عدد الصور | المقاس |
|---|---|---|---|
| `quran_images/` | `1.png` … `604.png` | 604 | 1024×1656 بخلفية شفافة |
| `quran_images_new/` | `image_Page1.png` … `image_Page622.png` | 622: الصفحات الـ604 ثم صفحات الخاتمة | 562×804 (وبعضها 562×882) |
| `quran_images_new_2/` | `1.png` … `604.png` | 604 | 456×672 |

تنص صفحات الخاتمة في `quran_images_new/` على أن حقوق طبعتها محفوظة لمجمع الملك فهد لطباعة المصحف الشريف. راجع شروط صاحب الحق قبل إعادة نشر الصور.

## التفاسير والتراجم

39 ملفًّا، في كل منها 6236 سجلًّا بالحقول `id` و`sura` و`aya` و`text`. ويحمل `russian.json` و`tafheem.json` حقلي `translation` و`tafsir` بدل `text`. وبعض الكتب فيها وسوم HTML.

- **العربية:** الطبري، وابن كثير، والقرطبي، والبغوي، والسعدي، والميسر، والوسيط، والتحرير والتنوير، وإعراب القرآن، ومعاني الكلمات.
- **اللغات الأخرى:** 29 ترجمة وتفسيرًا بـ 26 لغة.

أكثرها من [تطبيق آيات](https://quran.ksu.edu.sa/) بجامعة الملك سعود. وقائمة الملفات في [دليل المجلد](Tafaseer/README.md). والنصوص ملك لمؤلفيها ومترجميها وناشريها.

## تراجم QuranEnc

عشر تراجم (البنغالية، والألمانية، والفارسية، والفرنسية، والهندية، والإندونيسية، والماليزية، والروسية، والتركية، والأردية) بصيغة `.json.gz`. والإصدارات وبصمات الملفات في [دليل المجلد](Tafaseer/quranenc/README.md).

**الشروط:** المصدر [QuranEnc.com](https://quranenc.com). لا يُغيَّر النص ولا الحواشي، ويُذكر اسم الترجمة ورقم إصدارها و«المصدر: QuranEnc.com»، وتبقى قراءتها مجانية، ولا يوضع إعلان بجوارها.

## كتب الحديث

| الملف | الكتاب | السجلات |
|---|---|---:|
| `bukhari.json` | صحيح البخاري | 7,008 |
| `muslim.json` | صحيح مسلم | 5,362 |
| `abi_daud.json` | سنن أبي داود | 4,590 |
| `trmizi.json` | جامع الترمذي | 3,891 |
| `nasai.json` | سنن النسائي | 5,662 |
| `ibn_maja.json` | سنن ابن ماجه | 4,332 |
| `malik.json` | موطأ مالك | 1,594 |
| `ahmed.json` | مسند أحمد | 26,363 |
| `darimi.json` | سنن الدارمي | 3,367 |

في كل سجل: `number` و`hadith` (النص كاملًا) و`description` (الشرح، وهو خالٍ في كثير من السجلات وفي مسند أحمد وسنن الدارمي كلهما) و`searchTerm` (النص بلا تشكيل). والترقيم خاص بهذه البيانات وقد يخالف الطبعات المطبوعة.

## شروح الأحاديث

من [HadeethEnc.com](https://hadeethenc.com) بالبنغالية والألمانية والفارسية والفرنسية والهندية والإندونيسية والماليزية والتركية والأردية. ويختلف عدد الأحاديث من لغة إلى أخرى. والإصدارات في [دليل المجلد](AppContent/v1/sharh/README-2026-12-31.md).

**الشروط:** لا تُغيَّر النصوص، ويُذكر المصدر ورقم الإصدار، ولا يوضع إعلان بجوارها.

## المسابقات والأذكار المترجمة

3509 أسئلة في سبعة أقسام، كل قسم 50 مستوى (الأنبياء، والفقه، ومعلومات عامة، والحديث، والقرآن، والصحابة، والسيرة)، و338 ذكرًا ودعاءً، بالعربية والإنجليزية والتركية والأردية والفرنسية والإندونيسية والماليزية والروسية والألمانية والفارسية والبنغالية والهندية والصينية. وهي مفتوحة لمن أراد استخدامها في تطبيق أو موقع.

أُعدّت الترجمة بمساعدة الذكاء الاصطناعي ورُوجعت مرتين، ولا تغني عن الأصل العربي. وصيغة الملفات في [`AppContent/README.md`](AppContent/README.md).

## الأذكار المسموعة

يسرد [`manifest.json`](AppContent/v1/audio/azkar/manifest.json) كل مقطع (الملف والقارئ والحجم والبصمة والمدة)، ويربط كل ذكر بمقاطعه، ومفتاح الذكر هو بصمة SHA-256 لنصه العربي.

<!-- audio-counts: update this table and the total line from manifest.json when clips are added -->
| القارئ | المجلد | المقاطع | الأذكار المغطاة | المصدر | الترخيص |
|---|---|---:|---:|---|---|
| محمد جمعة | `opendua/` | 152 | 166 | [OpenDua](https://opendua.org/licence/audio) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| فارس عباد | `faris/` | 27 | 28 | [IslamHouse](https://islamhouse.com/ar/audios/289563/) | بإذن خاص فقط |
| حمد الدريهم | `duraihim/` | 18 | 18 | [IslamHouse](https://islamhouse.com/ar/audios/263352/) | بإذن خاص فقط |

المجموع 197 مقطعًا تغطي 190 ذكرًا.
<!-- /audio-counts -->

- **محمد جمعة:** يجوز لك استخدامها وفق CC BY 4.0 مع ذكر: «بصوت محمد جمعة، من مشروع OpenDua». وبعض الملفات مقطوعة من ملفات أطول دون إعادة ترميز. ولا يعني ذلك أن OpenDua تزكّي أي تطبيق يستخدمها.
- **فارس عباد وحمد الدريهم:** أذن IslamHouse.com كتابةً باستخدامها في تطبيقاتنا المجانية. وليس لها **ترخيص مفتوح**، ولا ينتقل هذا الإذن إليك. فاستأذن [IslamHouse](https://islamhouse.com) قبل استخدامها. وسطر المصدر: «حصن المسلم، بصوت فارس عباد. المصدر: IslamHouse.com» و«حصن المسلم، بصوت حمد الدريهم. المصدر: IslamHouse.com».

## الأذكار والأسماء

- [`azkar.json`](azkar.json): 337 سجلًّا (`category` و`zekr` و`count` و`description` و`reference`).
- [`names_of_allah.json`](names_of_allah.json): 99 اسمًا من أسماء الله الحسنى.
- [`names_of_moahmed.json`](names_of_moahmed.json): 90 اسمًا للنبي ﷺ.

## تطبيقات تستخدم هذه البيانات

- **ختمتي:** [أندرويد](https://play.google.com/store/apps/details?id=com.mohamednagdy.allquran) · [آيفون](https://apps.apple.com/app/id6740764793)
- **صحاح:** [أندرويد](https://play.google.com/store/apps/details?id=com.mohamednagdy.hadithbooks) · [آيفون](https://apps.apple.com/app/id6818958484)
- **تطبيقات الأجزاء والسور** على أندرويد.

## التراخيص

يضم المستودع مواد لأصحاب حقوق متعددين، **فلا يشمله ترخيص واحد**. فما ذُكرت شروطه أعلاه فالتزم بها، وما لم تُذكر له شروط فلا يُمنح لك هنا إذن باستخدامه، فارجع إلى صاحب الحق الأصلي. ويجب عرض نص القرآن وتراجمه والحديث دون أي تغيير.

## الإبلاغ عن خطأ

[افتح Issue](https://github.com/Mohamed-Nagdy/Quran-App-Data/issues/new) واذكر اسم الملف والموضع (السورة والآية، أو الكتاب والرقم، أو رقم السؤال `القسم/المستوى/الموضع`)، وما هو موجود وما هو الصواب، ومصدرك إن وُجد.

التطبيقات المثبّتة تقرأ الملفات المنشورة، ولذلك لا تُغيَّر المسارات الحالية ولا تُحذف.

## من المجتمع

- [خادم Laravel](https://github.com/elsayed85/quran) من elsayed85: يحوّل البيانات إلى قاعدة بيانات ويقدّم لها واجهة برمجية.
- [بيانات SQL](https://drive.google.com/file/d/1kpwlqjRGwuRBUYIN9_v37oUmBFt-rQiW/view?usp=sharing) · [فيديو](https://youtu.be/7VvlBOINfjQ)

</div>
