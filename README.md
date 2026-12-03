<div align="center">

<img src="docs/icon.png" width="96" alt="Voice Writer icon">

![Voice Writer](docs/banner.png)

Transcribe audio and video to text on your phone with Whisper, fully offline.

تفريغ الصوت والفيديو إلى نص بالعربية وغيرها على الهاتف بدون إنترنت باستخدام Whisper.

![release](https://img.shields.io/github/v/release/Abdelrahman1144/voice-writer?color=2563eb&label=release) ![downloads](https://img.shields.io/github/downloads/Abdelrahman1144/voice-writer/total?color=16a34a&label=downloads) ![platform](https://img.shields.io/badge/platform-Android-3ddc84?logo=android&logoColor=white) ![stars](https://img.shields.io/github/stars/Abdelrahman1144/voice-writer?style=flat&color=eab308) ![min Android](https://img.shields.io/badge/min%20Android-7.0%2B-0d9488) ![engine](https://img.shields.io/badge/engine-whisper.cpp-7c3aed) ![internet](https://img.shields.io/badge/internet-not%20needed-e11d48)

[✨ Features](#-features--المزايا) · [🆕 What's new](#-whats-new-in-v11--الجديد-في-النسخة-11) · [📊 Overview](#-overview--نظرة-عامة) · [📱 Screenshots](#-screenshots--لقطات-الشاشة) · [📥 Install](#-install--التثبيت) · [🧠 Models](#-models--النماذج) · [📦 Releases](#-releases--الإصدارات)

</div>

## ✨ Features / المزايا

| | English | العربية |
|---|---|---|
| 🎙️ | Transcribes audio and video to text with a Whisper model running on the phone | تفريغ الصوت والفيديو إلى نص بنموذج Whisper يعمل على الهاتف |
| 📴 | Works fully offline (via whisper.cpp) | يعمل بالكامل بدون إنترنت (عبر whisper.cpp) |
| 🗣️ | Arabic and about 99 other languages, with a language chip | العربية وحوالي 99 لغة، مع شريحة لاختيار اللغة |
| 🎞️ | Upload videos or upload audio from the phone library: each list shows only its own type, with name, duration, thumbnails and multi-select | رفع فيديو أو رفع صوت من مكتبة الجوال: كل قائمة تعرض نوعها فقط، مع الاسم والمدة وصورة مصغّرة واختيار عدة ملفات |
| 🎛️ | Or record live | أو تسجيل مباشر |
| 💾 | Saved transcriptions you can reopen, copy or share | تفريغات محفوظة يمكن إعادة فتحها ونسخها ومشاركتها |
| 🌗 | Light and dark modes | وضع فاتح وداكن |

## 🆕 What's new in v11 / الجديد في النسخة 11

| English | العربية |
|---|---|
| The app is now **Voice Writer** («كاتب الصوت»), replacing Nassi («نصّي»). Same package `app.stt.transcriber`, so it updates the old version in place and keeps your saved transcriptions. | التطبيق صار **«كاتب الصوت» (Voice Writer)** بدل «نصّي». نفس الحزمة `app.stt.transcriber`، فيتحدّث فوق النسخة القديمة وتحتفظ بتفريغاتك. |
| Picking files now comes from the phone library: **Upload video** lists videos only, **Upload audio** lists audio only, each with name, duration and multi-select, and one **Transcribe** button queues the files you chose. | اختيار الملفات صار من مكتبة الجوال: **رفع فيديو** يعرض الفيديوهات فقط، و**رفع صوت** يعرض ملفات الصوت فقط، مع الاسم والمدة واختيار عدة ملفات، وزر **تفريغ** يضيفها للطابور. |
| **Thumbnails**: a frame from each video, album art for audio. They load as rows appear, so long lists stay fast. | **صور مصغّرة**: لقطة من كل فيديو، وصورة الألبوم لملفات الصوت. تُحمَّل عند ظهور الصف فتبقى القائمة سريعة. |
| The video or audio permission is asked the first time. If you decline, or a file is not listed, the normal file picker and the **From files…** button still work. | إذن الوصول للفيديو أو الصوت يُطلب أول مرة. لو رفضت، أو الملف مو ظاهر بالقائمة، بيضل اختيار الملفات العادي وزر **من الملفات...** شغّالين. |
| The APK is `VoiceWriter-v11.apk`, the version name is `11`, and Settings shows "Voice Writer • version 11". | ملف الـAPK اسمه `VoiceWriter-v11.apk`، واسم النسخة `11`، والإعدادات فيها سطر «كاتب الصوت / Voice Writer • الإصدار 11». |

## 📊 Overview / نظرة عامة

![overview](docs/overview.png)

## 📱 Screenshots / لقطات الشاشة

<table>
<tr>
<td align="center" width="33%"><img src="docs/screenshots/01-pick-audio.jpg" width="220" alt="Pick audio files from the phone library"><br><sub>Pick audio files: name, duration, multi-select<br>اختيار ملفات الصوت: الاسم والمدة وتحديد متعدد</sub></td>
<td align="center" width="33%"><img src="docs/screenshots/02-pick-video.jpg" width="220" alt="Pick videos from the phone library"><br><sub>Pick videos: name, duration, multi-select<br>اختيار الفيديوهات: الاسم والمدة وتحديد متعدد</sub></td>
<td align="center" width="33%"><img src="docs/screenshots/03-pick-video-thumbnails.jpg" width="220" alt="Video picker with thumbnails"><br><sub>Video picker with thumbnails<br>قائمة الفيديوهات مع الصور المصغّرة</sub></td>
</tr>
</table>

## 📥 Install / التثبيت

1. Open the [latest release](https://github.com/Abdelrahman1144/voice-writer/releases/latest) and download `VoiceWriter-v11.apk`. / افتح [آخر إصدار](https://github.com/Abdelrahman1144/voice-writer/releases/latest) ونزّل `VoiceWriter-v11.apk`.
2. Open the file on your phone. Allow "Install from unknown sources" if Android asks. / افتح الملف على الهاتف. فعّل "التثبيت من مصادر غير معروفة" إن طلب الهاتف.
3. Package: `app.stt.transcriber`. Minimum Android 7.0 (API 24). / الحزمة: `app.stt.transcriber`. الحد الأدنى أندرويد 7.0 (API 24).
4. Coming from an older version called نصّي? Installing this APK updates it in place, same package, and your saved transcriptions stay. / جاي من نسخة قديمة اسمها «نصّي»؟ هذا الـAPK يحدّثها فوقها بنفس الحزمة، وتفريغاتك المحفوظة بتضل.

## 🧠 Models / النماذج

| | English | العربية |
|---|---|---|
| ⚡ | **Fast** (default): Whisper `base`, 78 MB, quicker, medium accuracy in Arabic | **سريع** (الافتراضي): Whisper `base`، 78 ميغا، أسرع، ودقته متوسطة بالعربي |
| 🎯 | **Accurate**: Whisper `small`, 252 MB, slower, better on dialects and noise | **أدق**: Whisper `small`، 252 ميغا، أبطأ، وأحسن مع اللهجات والضجيج |

Both models are downloaded once from Hugging Face, then transcription runs on the phone without internet. Speech recognition can still miss names, numbers or a sentence, so a quick review of the text is worth it. / النموذجان يُنزَّلان مرة واحدة من Hugging Face، وبعدها التفريغ يصير داخل الجوال بدون إنترنت. ومع ذلك قد يخطئ بالأسماء والأرقام أو يفوّت جملة، فمراجعة سريعة للنص مفيدة.

## 📦 Releases / الإصدارات

All versions 1 to 11 are on the [Releases page](https://github.com/Abdelrahman1144/voice-writer/releases) with notes for each one. APK only for now. / كل النسخ من 1 إلى 11 في [صفحة الإصدارات](https://github.com/Abdelrahman1144/voice-writer/releases) مع شرح ما يخص كل نسخة. الإصدارات APK فقط حالياً.

**Version numbering / ترقيم النسخ**

- Releases `v1` to `v6` were published under the old name Nassi («نصّي»), with in-app versions 1.0 to 1.6. / النسخ من `v1` إلى `v6` صدرت باسم «نصّي» القديم، ونسخة التطبيق الظاهرة 1.0 إلى 1.6.
- `v11` is the first release under the new name Voice Writer («كاتب الصوت»). The tag jumps from 6 to 11 because the number now follows the build counter, and the version shown in the app is `11`. / `v11` أول إصدار باسم «كاتب الصوت». القفزة من 6 إلى 11 لأن الرقم صار يتبع عدّاد البناء، والنسخة الظاهرة في التطبيق هي `11`.
- Going forward, versions continue from 11 (12, 13...), and the tag, the release title and the app version are the same number. / من الآن، الترقيم يكمل من 11 (12 و13...)، ويتطابق الوسم وعنوان الإصدار ونسخة التطبيق.


