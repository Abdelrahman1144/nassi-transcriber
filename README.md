<div align="center">

<img src="docs/icon.png" width="112" alt="Voice Writer">

# كاتب الصوت · Voice Writer

تفريغ الصوت والفيديو إلى نص على هاتفك، بالعربي وغيرها، بدون إنترنت باستخدام Whisper.

*Transcribe audio and video to text on your phone with Whisper, fully offline.*

![release](https://img.shields.io/github/v/release/Abdelrahman1144/voice-writer?style=for-the-badge&labelColor=4C1D95&color=7C3AED)
![downloads](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/Abdelrahman1144/voice-writer/main/docs/downloads.json&style=for-the-badge&labelColor=4C1D95&color=7C3AED)
![platform Android](https://img.shields.io/badge/platform-Android-7C3AED?style=for-the-badge&labelColor=4C1D95&color=7C3AED&logo=android&logoColor=white)
![min Android 7.0+](https://img.shields.io/badge/min%20Android-7.0%2B-6D28D9?style=for-the-badge&labelColor=4C1D95&color=6D28D9)
![engine whisper.cpp](https://img.shields.io/badge/engine-whisper.cpp-8B5CF6?style=for-the-badge&labelColor=4C1D95&color=8B5CF6)
![license All Rights Reserved](https://img.shields.io/badge/license-All%20Rights%20Reserved-6D28D9?style=for-the-badge&labelColor=4C1D95&color=6D28D9)

[🎯 إيه هو البرنامج؟](#s1) · [✨ أهم المزايا](#s2) · [🗂️ الصيغ المدعومة](#s3) · [📥 التركيب من ملف APK](#s4) · [🔄 التحديث](#s5) · [🕘 سجل الإصدارات](#s6) · [📸 لقطات الشاشة](#s7) · [📥 التحميل](#s8)

</div>


> ## ⚠️ Legal notice

> **All rights reserved.** Copyright © 2026 Abdelrahman A. Saeed. This repository and everything in it is the owner's property. Copying, republishing, modifying, redistributing or using any part of it, in whole or in part, is allowed **only** with the owner's personal permission, given by the owner's own mark. Any copy, fork, build or redistribution that does not carry the owner's mark is unauthorized use and is not permitted.
>
> **كل الحقوق محفوظة.** حقوق النشر © 2026 عبدالرحمن عبدالونيس سعيد. هذا المستودع وكل ما فيه ملك لصاحبه. النسخ أو إعادة النشر أو التعديل أو إعادة التوزيع أو استخدام أي جزء منه، كله أو بعضه، مسموح **فقط** بإذن شخصي من صاحب العمل، ويُوثَّق الإذن بعلامة الملكية الخاصة به. أي نسخة أو تفريعة أو بناء أو إعادة توزيع من غير علامة الملكية = استخدام غير مصرح به وغير مسموح.
>
> The owner's permission is the ownership marker `ABDO-OWN-voice-writer-2026`, which the owner writes on any copy he authorizes. A copy is authorized only if the owner has marked it with this marker. Removing, changing or forging the marker is not permitted.
>
> **إزاي الإذن بيتوثّق.** إذن صاحب العمل هو علامة الملكية `ABDO-OWN-voice-writer-2026`، وصاحب العمل بيكتبها على أي نسخة يصرّح بها. النسخة تعتبر مصرح بها فقط لو صاحب العمل حاطط عليها العلامة دي. إزالة العلامة أو تغييرها أو تزويرها غير مسموح.


<a id="s1"></a>

## 🎯 إيه هو البرنامج؟

اختار ملف صوت أو فيديو من مكتبة الهاتف، أو سجّل صوتك مباشرة، والتطبيق يحوّله لنص مكتوب بالعربي أو بأي لغة من حوالي 100 لغة. التفريغ بيحصل جوّه الهاتف بنموذج Whisper، فمش محتاج إنترنت بعد ما النموذج ينزّل مرة واحدة.

التفريغات بتتحفظ، وتقدر ترجع تفتحها أو تنسخها أو تشاركها.


<a id="s2"></a>

## ✨ أهم المزايا

| | الميزة | التفاصيل |
|---|---|---|
| 🎙️ | تفريغ على الهاتف | نموذج Whisper شغّال جوّه الهاتف، مش على سيرفر |
| 📴 | بدون إنترنت | بعد تنزيل النموذج مرة واحدة، كل حاجة بتشتغل أوفلاين |
| 🗣️ | عربي و99 لغة | شريحة لاختيار اللغة |
| 🎞️ | من مكتبة الهاتف | «رفع فيديو» بيعرض الفيديوهات بس، و«رفع صوت» بيعرض الصوت بس، بالاسم والمدة واختيار متعدد |
| 🖼️ | صور مصغّرة | لقطة من كل فيديو، وصورة الألبوم لملفات الصوت، بتتحمّل مع ظهور الصف |
| 🎛️ | تسجيل مباشر | أو سجّل صوتك من التطبيق |
| 💾 | تفريغات محفوظة | ترجع تفتحها أو تنسخها أو تشاركها |
| 🌗 | فاتح وداكن | وضع فاتح ووضع داكن |


<a id="s3"></a>

## 🗂️ الصيغ المدعومة

| النوع | من المكتبة | ملاحظة |
|---|---|---|
| صوت | «رفع صوت» | بالاسم والمدة وصورة الألبوم |
| فيديو | «رفع فيديو» | بالاسم والمدة وصورة مصغّرة من الفيديو |
| تسجيل مباشر | من التطبيق | من غير ملف |


<a id="s4"></a>

## 📥 التركيب من ملف APK / Install from the APK

1. افتح [صفحة الإصدارات](https://github.com/Abdelrahman1144/voice-writer/releases/latest) ونزّل `VoiceWriter-v11.apk`. / Open the [latest release](https://github.com/Abdelrahman1144/voice-writer/releases/latest) and download `VoiceWriter-v11.apk`.
2. افتح الملف على الهاتف. لو طلب أندرويد السماح بالتثبيت من مصدر غير معروف، فعّله. / Open the file on the phone. If Android asks, allow installing from this source.
3. الحزمة `app.stt.transcriber`، وأقل أندرويد 7.0 (API 24). جاي من نسخة قديمة اسمها «نصّي»؟ الـAPK ده بيحدّثها فوقها بنفس الحزمة وتفريغاتك المحفوظة بتضل. / Package `app.stt.transcriber`, Android 7.0+ (API 24). Coming from the older «نصّي» build? This APK updates it in place, same package, and your saved transcriptions stay.

<a id="s5"></a>

## 🔄 التحديث / Updates

التطبيق مش بيقرأ أي إعدادات من سيرفر، فالتحديث بييجي بملف APK جديد من [صفحة الإصدارات](https://github.com/Abdelrahman1144/voice-writer/releases). ثبّت النسخة الجديدة فوق القديمة بنفس مفتاح التوقيع وبياناتك بتضل زي ما هي. / The app does not read any settings from a server, so updates arrive as a new APK on the [Releases page](https://github.com/Abdelrahman1144/voice-writer/releases). Install it over the old version, same signing key, and your data stays.

<a id="s6"></a>

## 🕘 سجل الإصدارات / Version history

آخر 6 إصدارات، وكل الإصدارات في [صفحة الإصدارات](https://github.com/Abdelrahman1144/voice-writer/releases).

| الإصدار | التاريخ | اللي اتغير |
|---|---|---|
| [`v11`](https://github.com/Abdelrahman1144/voice-writer/releases/tag/v11) | 2026-12-01 | اسم جديد: «كاتب الصوت» (Voice Writer) بدل «نصّي». نفس الحزمة app.stt.transcriber، فيتحدّث فوق النسخة القديمة وتحتفظ بتفريغاتك المحفوظة. |
| [`v6`](https://github.com/Abdelrahman1144/voice-writer/releases/tag/v6) | 2026-12-01 | تغيير اسم التطبيق إلى «نصّي». أيقونة جديدة. نافذة تأكيد حذف بتصميم جديد، فيها خانة «لا تسألني مرة أخرى». |
| [`v5`](https://github.com/Abdelrahman1144/voice-writer/releases/tag/v5) | 2026-12-01 | قائمة «+» جديدة: رفع ملف صوت، رفع فيديو (اختيار عدة ملفات)، وتسجيل صوت مباشر. شريحة (chip) لاختيار اللغة. يتوقف التسجيل تلقائياً عند خروج التطبيق من الواجهة. |
| [`v4`](https://github.com/Abdelrahman1144/voice-writer/releases/tag/v4) | 2026-12-01 | واجهة جديدة: وضع فاتح وداكن حسب النظام وتصميم بتدرج أزرق. قائمة نتائج، وطابور لعدة ملفات. حفظ التفريغات وإعادة فتحها لاحقاً. |
| [`v3`](https://github.com/Abdelrahman1144/voice-writer/releases/tag/v3) | 2026-12-01 | تحسين البطارية: لم تعد الشاشة تبقى مضاءة أثناء العمل، وقفل المعالج (CPU wake lock) يعمل فقط أثناء التفريغ. يتوقف العمل عند إغلاق التطبيق. |
| [`v2`](https://github.com/Abdelrahman1144/voice-writer/releases/tag/v2) | 2026-12-01 | تسريع التفريغ: بناء مخصص لمعالجات ARMv8.2 بتعليمات dotprod وfp16. نماذج بصيغة q8_0 والنموذج الافتراضي base. تفعيل flash attention. |

**ترقيم النسخ / Version numbering**

- النسخ من `v1` إلى `v6` صدرت باسم «نصّي» القديم، ونسخة التطبيق الظاهرة 1.0 إلى 1.6.
- `v11` أول إصدار باسم «كاتب الصوت»، والقفزة من 6 لـ11 لأن الرقم صار يتبع عدّاد البناء.
- من الآن الترقيم يكمل من 11 (12 و13...)، والوسم وعنوان الإصدار ونسخة التطبيق نفس الرقم.

Releases `v1` to `v6` were published under the old name Nassi, with in-app versions 1.0 to 1.6. `v11` is the first release as Voice Writer, and the number now follows the build counter. From here on the tag, the release title and the app version are the same number.


<a id="s7"></a>

## 📸 لقطات الشاشة / Screenshots

اختيار الملفات من مكتبة الهاتف: الاسم والمدة واختيار متعدد. / Picking files from the phone library: name, duration, multi-select.

<div align="center">

<img src="docs/screenshots/01-pick-audio.jpg" width="210" alt="01-pick-audio.jpg"> <img src="docs/screenshots/02-pick-video.jpg" width="210" alt="02-pick-video.jpg"> <img src="docs/screenshots/03-pick-video-thumbnails.jpg" width="210" alt="03-pick-video-thumbnails.jpg">

</div>


<a id="s8"></a>

## 📥 التحميل / Download

**[⬇️ أحدث إصدار · Latest release](https://github.com/Abdelrahman1144/voice-writer/releases/latest)** — ملف `VoiceWriter-v11.apk`.

<a id="s9"></a>

## 🧠 النماذج / Models

| | English | العربية |
|---|---|---|
| ⚡ | **Fast** (default): Whisper `base`, 78 MB, quicker, medium accuracy in Arabic | **سريع** (الافتراضي): Whisper `base`، 78 ميغا، أسرع، ودقته متوسطة بالعربي |
| 🎯 | **Accurate**: Whisper `small`, 252 MB, slower, better on dialects and noise | **أدق**: Whisper `small`، 252 ميغا، أبطأ، وأحسن مع اللهجات والضجيج |

النموذجان بيتنزّلوا مرة واحدة، وبعدها التفريغ بيحصل جوّه الهاتف بدون إنترنت. ومع كده ممكن يغلط في الأسماء والأرقام أو يفوّت جملة، فمراجعة سريعة للنص مفيدة. / Both models download once, then transcription runs on the phone without internet. Speech recognition can still miss names, numbers or a sentence, so a quick review of the text is worth it.

<a id="s10"></a>

## ✨ المزايا الكاملة بالعربية

- تفريغ الصوت والفيديو إلى نص بنموذج Whisper شغّال على الهاتف.
- يعمل بالكامل بدون إنترنت بعد تنزيل النموذج (عبر whisper.cpp).
- العربية وحوالي 99 لغة، مع شريحة لاختيار اللغة.
- رفع فيديو أو رفع صوت من مكتبة الهاتف: كل قائمة بتعرض نوعها بس، مع الاسم والمدة وصورة مصغّرة واختيار متعدد.
- تسجيل مباشر من التطبيق.
- صور مصغّرة بتتحمّل مع ظهور الصف، فالقوائم الطويلة بتفضل سريعة.
- تفريغات محفوظة تقدر ترجع تفتحها أو تنسخها أو تشاركها.
- وضع فاتح ووضع داكن.

<a id="s11"></a>

## ✨ Full features in English

- Transcribes audio and video to text with a Whisper model running on the phone.
- Works fully offline after the model is downloaded (via whisper.cpp).
- Arabic and about 99 other languages, with a language chip.
- Upload video or upload audio from the phone library: each list shows only its own type, with name, duration, thumbnails and multi-select.
- Record live from the app.
- Thumbnails load as rows appear, so long lists stay fast.
- Saved transcriptions you can reopen, copy or share.
- Light and dark modes.

<a id="s12"></a>

## 🔒 التوافق والخصوصية / Compatibility and privacy

| | English | العربية |
|---|---|---|
| 📱 | Package `app.stt.transcriber`. Android 7.0+ (API 24). | الحزمة `app.stt.transcriber`. أندرويد 7.0 أو أحدث (API 24). |
| 🌐 | The models download once from Hugging Face. After that no internet is needed. | النماذج بتتنزّل مرة واحدة من Hugging Face. بعدها مفيش إنترنت مطلوب. |
| 💾 | Files and transcriptions stay on the phone. | الملفات والتفريغات بتفضل على الهاتف. |
| 🧩 | APK only for now. The source is not published in this repository yet. | APK فقط حالياً. المصدر لسه مش منشور في المستودع ده. |


<a id="s13"></a>

## 🧩 البناء من المصدر / Build from source

الإصدارات APK فقط حالياً، والمصدر مش منشور في المستودع ده. / Releases are APK only for now, and the source is not published in this repository.

<a id="s14"></a>

## 👨‍💻 المطور / Developer

**عبدالرحمن عبدالونيس** — [@Abdelrahman1144](https://github.com/Abdelrahman1144)

تطبيقات أندرويد عربية، مجانية وبدون إعلانات. / Arabic-first Android apps. Free, no ads.

**صدقة جارية على والداي، الله يعطيهم الصحة والعافية.**

© جميع الحقوق محفوظة. / All rights reserved.
