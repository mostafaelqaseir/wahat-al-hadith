<div align="center">

![واحة الحديث • Hadith Oasis](assets/share-3.jpg)

# واحة الحديث · Hadith Oasis

[**فتح التطبيق ↗**](https://mostafaelqaseir.github.io/wahat-al-hadith/)　 ·　 [English](#english)　 ·　 [الهيكل · Structure](#structure)

</div>

<div dir="rtl">

## نظرة عامة

استكشف الكتب الستة وتتبع الرواة في شجرة الإسناد، أو استمع إلى الشروح المختارة.

**الكتب الستة وشجرة الرواة والتراجم والشروح والمتون**

افتح **المكتبة الشاملة** وجرّب البحث عن «فتح الباري». يمكنك اختيار قسم ثم الضغط على عنوان لقراءة الكتاب في موقعه الأصلي. يضم الفهرس ٢٬٠٣٧ مدخلًا للعناوين والمؤلفين، ويُحمّل عند فتحه فقط. البحث في نصوص الكتب متاح عبر رابط الشاملة.

يشارك زر **مشاركة التطبيق** وصفًا ورابطًا، وينسخهما عند غياب المشاركة الأصلية. معاينة الصورة تعتمد على التطبيق المستقبِل.

> استُخرجت الأسانيد وطُوبقت بعض الشروح آليًا. راجع المصادر قبل الاستشهاد أو الحكم على حديث.

</div>

<p align="center"><img src="assets/screens.jpg" width="760" alt="الشاشة الرئيسية ونتائج البحث • Home and catalogue search"></p>

## English

Explore the six hadith collections, follow transmission chains and listen to selected recorded lessons.

**Six collections, narrator tree, biographies, commentary and study texts**

Open **المكتبة الشاملة** and try `فتح الباري`. Filter by category or author. The 2,037-entry title index loads on demand. Full texts open on Shamela. **مشاركة التطبيق** shares the app description and URL or copies them. Link previews depend on the receiving client.

> Automated chain extraction and commentary matching require scholarly review. Verify the original sources before citing or grading a report.

## Structure

| Path | الوظيفة | Responsibility |
| --- | --- | --- |
| `index.html` | الكتب الستة وشجرة الرواة والتراجم والشروح والمتون | Six collections, narrator tree, biographies, commentary and study texts |
| `assets/library.js` | فلترة الفهرس ومشاركة التطبيق | Catalogue filters and share controls |
| `assets/voice.js` | القراءة الصوتية والبحث بالصوت | Read-aloud and voice search |
| `assets/shamela.json` | القسم ومعرّف الكتاب والعنوان والمؤلف | Category ID, book ID, title, author |
| `assets/share-3.jpg` | غلاف معاينة الرابط | Social preview, 1200 × 630 |
| `assets/screens.jpg` | لقطات من واجهة الهاتف | Mobile screenshots |
| [APPLE-UI-INSTRUCTIONS.md](APPLE-UI-INSTRUCTIONS.md) | دليل التصميم | Interface guidelines |

### التشغيل والتحديث · Run and maintain

```sh
python3 -m http.server 8000
```

من جذر المشروع افتح [النسخة المحلية](http://localhost:8000/). حدّث الفهرس من أقسام الشاملة مع الحفاظ على ترتيب الحقول ومعرّفات الكتب. اختبر البحث والمشاركة على هاتف قبل النشر.

Serve the repository root and open [localhost](http://localhost:8000/). No build or API key is required. Refresh the catalogue from the relevant categories, preserve IDs and field order, then test search and sharing. GitHub Pages serves the root of `main`.

### المصادر · Sources

[السنة](https://shamela.ws/category/6) · [الشروح](https://shamela.ws/category/7) · [التخريج](https://shamela.ws/category/8) · [العلل](https://shamela.ws/category/9) · [علوم الحديث](https://shamela.ws/category/10)

الفهرس لقطة ثابتة من العناوين، ولا يشمل ترخيصًا لإعادة نشر الكتب أو التسجيلات.  
This catalogue is a static snapshot. Linked editions and recordings retain their respective rights.

[Quran](https://mostafaelqaseir.github.io/quran/) · [Hadith](https://mostafaelqaseir.github.io/wahat-al-hadith/) · [Oasis](https://mostafaelqaseir.github.io/wahat-al-ulum/)

<details><summary>المزايا والمنهجية · Detailed features and methodology</summary>

- **المدارات والشجرة معًا**: شبكة إسناد تفاعلية والتبديل بين العرضين، وطريق بين راويين.
- **34,153 موضع حديث** وآلاف الرواة وروابط الإسناد مستخرجة آليًا من مصادر مفتوحة موثقة.
- **تراجم الرواة**: من تقريب التهذيب، مع الشيوخ والتلاميذ والأحاديث والدرجات.
- **تحقّق من حديث** وقسم **الضعيف والموضوع** و**مصطلح الحديث** و**اختبر نفسك**.
- **بحث وفلاتر** عبر الكتب والرواة والأحاديث، وقسم **المصادر والمنهجية**.
- **تصميم Apple**: Liquid Glass فاتح افتراضيًا، شريط تبويبات سفلي زجاجي عائم وأوراق سفلية على الجوال وشريط جانبي زجاجي على الشاشات الواسعة، مظهر فاتح/داكن/النظام، عربي RTL كامل.
> تنبيه منهجي: استخراج الأسانيد آلي غير مراجع من متخصص، فلا يُعتمد عليه وحده في نقل حديث أو الحكم عليه.
- **Orbits and tree together**: an interactive isnad network with view switching and a path finder between two narrators.
- **34,153 hadith positions**, thousands of narrators and isnad links, extracted automatically from documented open sources.
- **Narrator biographies** from *Taqrib al-Tahdhib*, with teachers, students, hadiths, and grades.
- **Verify a hadith**, **weak & fabricated**, **hadith terminology**, and a **quiz** section.
- **Search and filters** across books, narrators, and hadiths, plus a **sources & methodology** section.
- **Apple design**: light-first Liquid Glass, a floating glass tab bar and bottom sheets on mobile, a glass sidebar on wide screens, light/dark/system appearance, in full Arabic RTL.
> Methodological note: isnad extraction is automated and not specialist-reviewed; do not rely on it alone to transmit or judge a hadith.

</details>


## بطاقة المشاركة والصوت الطبيعي

زر «مشاركة كبطاقة» يرسم النص صورة (`assets/card.js`). القراءة الآلية تستعمل صوت «كريم» المفتوح من `/wahat-al-ulum/assets/tts/`، وتفاصيله وتراخيصه في README ذلك المجلد. إن لم يتوفر يُستعمل صوت الجهاز. تُنسخ `card.js` و`voice.js` كما هما من `wahat-al-ulum/assets/js/`.
