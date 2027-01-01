<div align="center">

# Quran App Data

**Open data for Quran, Hadith and adhkar apps: JSON files, Mushaf page images and recited adhkar.**

**English** · [العربية](README.ar.md)

<img src="quran_images_new_2/3.png" alt="Mushaf page 3, brown frame" width="230">&nbsp;&nbsp;<img src="quran_images_new/image_Page3.png" alt="Mushaf page 3, green frame" width="230">

</div>

Every file can be downloaded on its own over HTTPS. No key, no sign-up, no server.

## Contents

| Data | What is inside | Folder or file | Size |
|---|---|---|---|
| [Quran text](#quran-text-and-metadata) | 114 suras, one file each | `Quran Suras/` | 1.5 MB |
| [Quran metadata](#quran-text-and-metadata) | Suras, juz, pages, rub, manzil, ruku, sajda | `quran_metadata/` | < 1 MB |
| [Mushaf pages](#mushaf-page-images) | Three sets of PNG page images | `quran_images*/` | 42–297 MB per set |
| [Tafsir and translations](#tafsir-and-translations) | 39 books, ayah by ayah | `Tafaseer/` | 219 MB |
| [QuranEnc translations](#quranenc-translations) | 10 translations with footnotes | `Tafaseer/quranenc/` | 5 MB |
| [Hadith books](#hadith-books) | 9 books, 62,169 records | `Hadith Books Json/` | 221 MB |
| [Hadith explanations](#hadith-explanations) | HadeethEnc, 9 languages | `AppContent/v1/sharh/` | 10 MB |
| [Quizzes](#quizzes-and-translated-adhkar) | 3,509 questions, 13 languages | `AppContent/v1/quiz/` | |
| [Translated adhkar](#quizzes-and-translated-adhkar) | 338 adhkar and duas, 13 languages | `AppContent/v1/azkar/` | |
| [Recited adhkar](#recited-adhkar-audio) | MP3 clips, 3 reciters | `AppContent/v1/audio/azkar/` | 44 MB |
| [Adhkar and names](#adhkar-and-names) | 337 adhkar, names of Allah, names of the Prophet ﷺ | `*.json` | < 1 MB |

## Quick start

The address of any file is this base followed by its path (write a space as `%20`):

```text
https://raw.githubusercontent.com/Mohamed-Nagdy/Quran-App-Data/main/
```

```python
import json, urllib.request

BASE = "https://raw.githubusercontent.com/Mohamed-Nagdy/Quran-App-Data/main/"

with urllib.request.urlopen(BASE + "Tafaseer/en_sahih.json") as r:
    ayat = json.load(r)

print(len(ayat), "ayat")   # 6236 ayat
print(ayat[0]["text"])     # In the name of Allah, the Entirely Merciful, ...
```

The whole repository is large (about 1.5 GB on disk). To get only the folders you need:

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/Mohamed-Nagdy/Quran-App-Data
cd Quran-App-Data
git sparse-checkout set AppContent quran_metadata
```

## Quran text and metadata

- [`Quran Suras/surah_1.json`](Quran%20Suras/surah_1.json) … `surah_114.json`: `index`, `name`, `verse` (`verse_1`, `verse_2`, …), `count`, `juz`. In 112 suras the basmala is stored as `verse_0`.
- [`quran_metadata/`](quran_metadata/README.md): `surah`, `juz`, `page`, `rub` (240), `manzil` (7), `ruku` (556) and `sajda` (15). Partly based on [Tanzil metadata](http://tanzil.net/docs/quran_data); details in the folder's README.

## Mushaf page images

| Folder | File names | Images | Pixels |
|---|---|---|---|
| `quran_images/` | `1.png` … `604.png` | 604 | 1024×1656, transparent background |
| `quran_images_new/` | `image_Page1.png` … `image_Page622.png` | 622: the 604 pages, then the closing pages | 562×804 (some 562×882) |
| `quran_images_new_2/` | `1.png` … `604.png` | 604 | 456×672 |

The closing pages in `quran_images_new/` state that rights to that print are reserved by the King Fahd Complex for the Printing of the Holy Quran. Check the rights holder's terms before you republish page images.

## Tafsir and translations

39 files, each a list of 6236 records `{id, sura, aya, text}`. `russian.json` and `tafheem.json` have `translation` and `tafsir` instead of `text`. Some books contain HTML.

- **Arabic:** al-Tabari, Ibn Kathir, al-Qurtubi, al-Baghawi, al-Saadi, al-Muyassar, al-Wasit, al-Tahrir wa al-Tanwir, i'rab, word meanings.
- **Other languages:** 29 translations and commentaries in 26 languages.

Most come from the [Ayat](https://quran.ksu.edu.sa/) application of King Saud University. The [folder's README](Tafaseer/README.md) lists every file and its book. The texts belong to their authors, translators and publishers.

## QuranEnc translations

Ten translations (bn, de, fa, fr, hi, id, ms, ru, tr, ur) as `.json.gz`: `sura`, `aya`, `text`, `notes`. Files, release numbers and SHA-256 are in the [folder's README](Tafaseer/quranenc/README.md).

**Terms:** source [QuranEnc.com](https://quranenc.com). Do not change the text or footnotes, show the translation's name, release number and «المصدر: QuranEnc.com», keep it free to read, and put no advertisement beside it.

## Hadith books

| File | Book | Records |
|---|---|---:|
| `bukhari.json` | Sahih al-Bukhari | 7,008 |
| `muslim.json` | Sahih Muslim | 5,362 |
| `abi_daud.json` | Sunan Abi Dawud | 4,590 |
| `trmizi.json` | Jami' al-Tirmidhi | 3,891 |
| `nasai.json` | Sunan al-Nasa'i | 5,662 |
| `ibn_maja.json` | Sunan Ibn Majah | 4,332 |
| `malik.json` | Muwatta Malik | 1,594 |
| `ahmed.json` | Musnad Ahmad | 26,363 |
| `darimi.json` | Sunan al-Darimi | 3,367 |

Each record: `number`, `hadith` (full text), `description` (commentary; empty in many records and in all of Ahmad and al-Darimi) and `searchTerm` (the text without diacritics). Numbering is this data set's own and may differ from printed editions.

## Hadith explanations

From [HadeethEnc.com](https://hadeethenc.com) in bn, de, fa, fr, hi, id, ms, tr and ur, as `.json.gz`: categories, and for each hadith its text, explanation and benefits. The number of hadiths differs by language. Releases and SHA-256 are in the [folder's README](AppContent/v1/sharh/README-2026-12-31.md).

**Terms:** do not change the texts, name the source and the release number, and put no advertisement beside them.

## Quizzes and translated adhkar

3,509 quiz questions in seven categories of 50 levels (prophets, fiqh, general, hadith, Quran, companions, seerah) and 338 adhkar and duas, in Arabic, English, Turkish, Urdu, French, Indonesian, Malay, Russian, German, Persian, Bengali, Hindi and Chinese. Free to use in any app or website.

Translations were prepared with AI assistance and read twice; they do not replace the Arabic. File formats and the rules for showing a translated question are in [`AppContent/README.md`](AppContent/README.md).

## Recited adhkar (audio)

[`manifest.json`](AppContent/v1/audio/azkar/manifest.json) lists every clip (file, reciter, size, SHA-256, length in ms) and links each dhikr to its clips. The key of a dhikr is the SHA-256 of its Arabic text.

<!-- audio-counts: update this table and the total line from manifest.json when clips are added -->
| Reciter | Folder | Clips | Adhkar covered | Source | Licence |
|---|---|---:|---:|---|---|
| Muhammad Jumah | `opendua/` | 152 | 166 | [OpenDua](https://opendua.org/licence/audio) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Faris Abbad | `faris/` | 27 | 28 | [IslamHouse](https://islamhouse.com/ar/audios/289563/) | By permission only |
| Hamad Al-Duraihim | `duraihim/` | 18 | 18 | [IslamHouse](https://islamhouse.com/ar/audios/263352/) | By permission only |

197 clips covering 190 adhkar.
<!-- /audio-counts -->

- **Muhammad Jumah:** you may reuse these under CC BY 4.0 with this credit: *Recitation by Muhammad Jumah for OpenDua*. A few files are cut from longer ones without re-encoding. OpenDua does not endorse any app that uses them.
- **Faris Abbad and Hamad Al-Duraihim:** IslamHouse.com gave written permission to use these recordings in our free apps. There is **no open licence**, and that permission does not pass to you. Ask [IslamHouse](https://islamhouse.com) before using them. Credit lines: «حصن المسلم، بصوت فارس عباد. المصدر: IslamHouse.com» and «حصن المسلم، بصوت حمد الدريهم. المصدر: IslamHouse.com».

## Adhkar and names

- [`azkar.json`](azkar.json): 337 records (`category`, `zekr`, `count`, `description`, `reference`).
- [`names_of_allah.json`](names_of_allah.json): 99 names.
- [`names_of_moahmed.json`](names_of_moahmed.json): 90 names of the Prophet ﷺ.

## Apps that use this data

- **Khatmati «ختمتي»:** [Android](https://play.google.com/store/apps/details?id=com.mohamednagdy.allquran) · [iOS](https://apps.apple.com/app/id6740764793)
- **Sihah «صحاح»:** [Android](https://play.google.com/store/apps/details?id=com.mohamednagdy.hadithbooks) · [iOS](https://apps.apple.com/app/id6818958484)
- **Juz and Surah apps** on Android.

## Licences

This repository holds material from several owners, so **no single licence covers all of it**. Where a section above states terms, follow them. Where it states none, none is granted here: check with the original rights holder. The Quran text, its translations and the Hadith must be presented without alteration.

## Report a mistake

Please [open an issue](https://github.com/Mohamed-Nagdy/Quran-App-Data/issues/new) with the file name and the place (sura and ayah, book and number, or question id `category/level/position`), what is there and what is correct, and a source if you have one.

Published files are read by installed apps, so existing paths are not renamed or removed.

## From the community

- [Laravel server](https://github.com/elsayed85/quran) by elsayed85: loads the data into a database and serves an API.
- [SQL data](https://drive.google.com/file/d/1kpwlqjRGwuRBUYIN9_v37oUmBFt-rQiW/view?usp=sharing) · [Video](https://youtu.be/7VvlBOINfjQ)
