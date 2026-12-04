# Lingovato 日本語 (Nihongo)

منصة تفاعلية للناطقين بالعربية لتعلم اليابانية الحديثة. 100 تدريب محادثة و100 تدريب مفردات في كل مستوى من A1 إلى C2 (1200 إجمالاً)، و36 حواراً مترجماً. المستويات استرشادية وليست معادلة رسمية لـ JLPT. تتضمن المفردات القراءة بالكانا، وقسماً للأبجديتين والكانجي.

## تشغيل ونشر
افتح `index.html` أو ارفع ملفات الأرشيف إلى جذر repository باسم `lingovato-nihongo` على GitHub. اختر Settings → Pages → Deploy from a branch → main → /(root) → Save. يعمل الصوت على HTTPS أو localhost في متصفح يدعم Web Speech API، بعد إذن الميكروفون.

## الصوت والتقييم
إعداد اللغة ja-JP. يستخدم الاستوديو التعرف على الكلام ومقارنة وحدات النص بواسطة Intl.Segmenter، أو الرموز المنفردة عند عدم الدعم. لا يقيس النبر اللحني أو مخارج الحروف، وقد تختلف الكتابة بالكانا والكانجي مع صحة النطق. قد يرسل المتصفح الصوت إلى مزود خدمة التعرف. تقدم الطالب محلي في localStorage؛ الشهادات تدريبية غير رسمية. المهام المفتوحة تقييم ذاتي وليست مدرس ذكاء اصطناعي. بعض مهام B1–C2 تشترك في قوالب تعليمية مختلفة الموضوع. المحتوى لم يخضع لمراجعة لغوية مستقلة.

## الصور
الصور الفوتوغرافية الخارجية (تحتاج اتصالاً بالإنترنت، ويُعرض بديل نصي عند تعذر التحميل). العرض مقصوص بصرياً باستخدام CSS دون تعديل الملف الأصلي.
- [Shibuya Crossing](https://commons.wikimedia.org/wiki/File:Shibuya_Crossing_(53333897665).jpg) — Dick Thomas Johnson, [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/).
- [Torii in Fushimi Inari Shrine](https://commons.wikimedia.org/wiki/File:Torii_in_Fushimi_Inari_Shrime_(11315842023).jpg) — Takashi Hososhima, [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/).
- [Two young women talking at a cafe table](https://unsplash.com/photos/two-young-women-talking-at-a-cafe-table-d7jgsEdPcpw) — Julio Lopez, [Unsplash License](https://unsplash.com/license). صورة توضيحية عامة للمحادثة وليست بالضرورة في اليابان.

## Files
`index.html` is self-contained apart from external photos and browser speech services. `exercise-bank.json` and `dialogues.json` are editable content exports; the website uses the embedded copies in index.html.
