# كاروسيل متصل

تطبيق للماك والويندوز لكاروسيل انستقرام متصل: تحط صورك وفيديوهاتك جنب بعض على شرايح متصلة، وكل شريحة تنحفظ بروحها (صورة أو فيديو).

## فيديو الشرح

<p align="center"><a href="https://majedphotos.github.io/seamless-carousel/"><img src="docs/explainer-poster.jpg" alt="فيديو الشرح" width="280"></a><br>اضغط الصورة تشوف الفيديو</p>

![كاروسيل متصل](docs/screenshot.png)

## شلون تاخذه

افتح كلود (تطبيق الماك) واكتب له:

> ابنِ لي التطبيق اللي بهالريبو وانشره كتطبيق أقدر أثبّته: https://github.com/majedphotos/seamless-carousel

بعدها افتح الرابط اللي يعطيك إياه واختر «ثبّت كتطبيق».

## الميزات
- مقاسات 4:5 و1:1 و3:4، من شريحة لين 20.
- صور وفيديو وملفات كاميرا خام (NEF وغيرها)، ونص عربي.
- قص بأسهم الزايد، مراية، تكرار، تراجع، تكبير العرض، واختيار أكثر من عنصر.
- قص أول الفيديو وآخره بشريط فريمات مثل الآيفون، وزر «اسمع» تسمع فيه صوت المقطع.
- إطار الكاميرا (أبيض، أسود، فيلم) ببيانات الكاميرا، وزر «على كل الصور».
- معاينة الكاروسيل بأسهم ونقاط.

---

## For Claude (instructions when someone asks you to build this)

The whole app is the single file `index.html`. Do not rewrite or "improve" it: publish it as is.

1. Read `index.html` in full.
2. Publish it as an Artifact with `capabilities: {"desktop": {}, "downloads": true}`. The manifest tag inside the file already asks for `full-access`.
3. Give the person the link and tell them to choose **Install as app** from its menu in the Claude desktop app.

How saving works:
- With full access, which the platform grants because the person is now the artifact's own author, slides are saved to `~/Pictures/Seamless-Carousel/<date>/`. Video slides use `ffmpeg` when it is installed (`brew install ffmpeg`); without it they are recorded inside the page.
- Without full access, every slide is downloaded in one zip to the Downloads folder.
