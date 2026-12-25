# Mojarreb Study Summarizer

**[العربية](#العربية) · [English](#english)**

---

<div dir="rtl">

## العربية

اسكيل (Skill) مجاني ومفتوح المصدر لـ Claude، يحوّل محاضراتك وكتبك وملفاتك الدراسية إلى ملخصات منظمة تعتمد على المصدر نفسه، ومعها تقرير يوضح ما تمت تغطيته وما لم تتم تغطيته.

إعداد: **Mohamed El Saqa | Mojarreb**

### لمن هذا الاسكيل؟

لطلاب الجامعة في كل التخصصات، سواء كان المنهج بالعربية أو بالإنجليزية أو بالاثنين معًا: الطب والعلوم الصحية، والهندسة والرياضيات، والعلوم، والحاسبات، والتجارة، والحقوق، والآداب والعلوم الإنسانية، واللغات.

### ماذا يفعل؟

- **ثلاثة أنواع من الملخصات:**

| النوع | متى تستخدمه | مثال على الطلب |
|---|---|---|
| ملخص مفصل | عندما تريد فهم مادة صعبة | «اشرحلي المحاضرة دي بالتفصيل» |
| ملخص مراجعة (الافتراضي) | عند التحضير للامتحان | «اعمل ملخص للمحاضرة دي» |
| مراجعة سريعة | قبل الامتحان مباشرة | «عايز مراجعة سريعة» |

- **يلتزم بالمصدر:** لا يضيف معلومة من خارج المحاضرة إلا بعلامة واضحة تقول إنها إضافة.
- **تقرير تغطية:** جدول في نهاية الملخص يوضح حالة كل جزء: مغطى، أو مختصر، أو يحتاج مراجعة، أو غير مقروء، أو لم يُعالج.
- **المناهج العربية والإنجليزية:** الشرح يكون بلغتك أنت، والمصطلحات تبقى بلغة المحاضرة لأنها لغة الامتحان:

| لغة المحاضرة | تكتب بالعربية | تكتب بالإنجليزية |
|---|---|---|
| إنجليزية | شرح بالعربية مع المصطلح الإنجليزي ومعناه، مثل Depolarization (إزالة الاستقطاب) | ملخص بالإنجليزية بالكامل |
| عربية | ملخص بالعربية بالكامل بمصطلحات المحاضرة ورموزها، مثل جا وجتا | شرح بالإنجليزية مع المصطلح العربي ومعناه |

  لو أردت لغة معينة، اكتبها في طلبك، مثل «لخصها بالإنجليزي».
- **القوانين والمعادلات:** تُنقل كما هي مع الرموز والوحدات والشروط، وأي معادلة غير واضحة يُنبَّه إليها بدلًا من تخمينها.
- **الجداول والرسومات:** يشرح المهم منها إذا كانت البيئة تسمح بقراءة الصفحات بصريًا.
- **التناقضات:** إذا ذكرت المحاضرة معلومتين متعارضتين، يعرض الاثنتين مع مكان كل منهما.
- **أكثر من محاضرة:** ملخص مستقل لكل محاضرة، وملخص مجمّع عند الطلب.
- **عند الطلب فقط:** بطاقات مراجعة (Flashcards)، وأسئلة اختيار من متعدد، وأسئلة مقالية، وقوائم مراجعة، وقاموس مصطلحات.

### التثبيت على Claude.ai

**1. فعّل تنفيذ الكود وإنشاء الملفات.** من Settings ثم Capabilities، شغّل **Code execution and file creation** (قد يظهر عندك باسم Create and edit files). في حسابات Team و Enterprise قد يحتاج مدير المؤسسة إلى تفعيله مع Skills.

**2. حمّل ملف الاسكيل.** افتح [mojarreb-study-summarizer-v1.1.0.zip](dist/mojarreb-study-summarizer-v1.1.0.zip) واضغط زر التحميل (Download raw file). لا تفك ضغط الملف.

> ⚠️ لا تستخدم زر **Code ← Download ZIP** الأخضر، لأنه يحمّل المشروع كله وليس الاسكيل، ولن يعمل عند رفعه.

**3. ارفع الملف.** اختر الطريق الذي يظهر في حسابك:

- **الطريق الأول:** Plugins ← Add ← Upload plugin، ثم اختر ملف الـ ZIP.
- **الطريق الثاني:** Customize ← Skills ← زر + ← Create skill ← Upload a skill، ثم اختر ملف الـ ZIP.

**4. تأكد أن الاسكيل مفعّل**، ثم افتح محادثة جديدة وارفع محاضرتك واكتب: «اعمل ملخص للمحاضرة دي».

وجود المشروع على GitHub لا يعني أنه مثبّت عندك. كل شخص يحتاج إلى رفع الملف على حسابه بنفسه.

أسماء الأزرار مأخوذة من [صفحة المساعدة الرسمية](https://support.claude.com/en/articles/12512180-use-skills-in-claude) في ديسمبر 2026، وقد تتغير مع تحديثات Claude.

**في Claude Code:** انسخ مجلد `skill/mojarreb-study-summarizer` إلى `~/.claude/skills/`.

**تستخدم أداة ذكاء اصطناعي أخرى؟** انسخ محتوى [PORTABLE_PROMPT.md](PORTABLE_PROMPT.md) يدويًا في المحادثة.

### أمثلة على الاستخدام

- «اعمل ملخص للمحاضرة دي»
- «عايز ملخص للمراجعة قبل الامتحان»
- «اشرحلي الأجزاء الصعبة»
- «طلعلي كل القوانين اللي في المحاضرة»
- «قارنلي بين المحاضرتين دول»
- «اعمل 10 أسئلة اختياري على المحاضرة»

أمثلة كاملة من تشغيل فعلي للاسكيل: [فسيولوجي](examples/physiology-example.md)، [هندسة](examples/engineering-example.md)، [علوم إنسانية](examples/humanities-example.md)، [قانون بمنهج عربي](examples/arabic-law-example.md).

### الصيغ المدعومة وحدودها

| الصيغة | ملاحظات |
|---|---|
| PDF | الأفضل أن يكون بنص قابل للتحديد. الملفات الممسوحة ضوئيًا تعتمد على وضوح الصورة |
| PPTX | قد لا تُقرأ النصوص الموجودة داخل الصور |
| DOCX | قد تسقط بعض المعادلات أو مربعات النص |
| TXT و Markdown | لا توجد أرقام صفحات، فتكون الإشارة إلى العناوين |
| الصور | صوّر الصفحة كاملة وبإضاءة جيدة |

- قراءة الملفات والصور تعتمد على إمكانيات Claude في حسابك، والاسكيل لا يضيف قدرات قراءة جديدة.
- الملفات الطويلة جدًا قد تُلخَّص على مراحل، والتقرير يوضح أين توقف.
- هناك حد لحجم الملفات ولعدد الرسائل يختلف حسب خطتك.

**مهم:** الملخص مُولَّد بالذكاء الاصطناعي وقد يحتوي على أخطاء. هو يساعدك على التنظيم والفهم والمراجعة، ولا يغني عن المصدر الأصلي. راجع القوانين والأرقام المهمة على المحاضرة.

### التحديث

1. راجع [CHANGELOG.md](CHANGELOG.md) لمعرفة الجديد.
2. احذف النسخة القديمة من قائمة الاسكيلز في حسابك.
3. حمّل أحدث ملف ZIP من مجلد `dist` وارفعه بنفس خطوات التثبيت.

### الإبلاغ عن مشكلة

افتح Issue من تبويب **Issues** في هذا المستودع، واكتب: المادة، وصيغة الملف، وما طلبته، وما الخطأ الذي ظهر. لا ترفع ملفات لا تملك حق نشرها، ولا أي بيانات شخصية.

### الترخيص

[رخصة MIT](LICENSE). يمكنك استخدام المشروع وتعديله ونشره بشرط الاحتفاظ بإشعار حقوق النشر: **Mohamed El Saqa | Mojarreb**.

هذا مشروع مستقل، وليس منتجًا رسميًا من Anthropic.

</div>

---

## English

A free, open-source Skill for Claude that turns lectures, textbooks and study files into structured summaries grounded in the source, each with a report of what was and was not covered.

Created by **Mohamed El Saqa | Mojarreb**

### Who it is for

University students in any discipline, with Arabic, English or mixed curricula: medicine and health, engineering and mathematics, sciences, computing, business, law, humanities, social sciences and languages.

### What it does

| Mode | Use it for | Example request |
|---|---|---|
| Detailed Summary | Understanding difficult material | "Explain this lecture in detail" |
| Revision Summary (default) | Preparing for exams | "Summarize this lecture" |
| Quick Review | A last pass before the exam | "Create a quick revision sheet" |

- **Source-based:** anything not in your material is labelled as an addition.
- **Coverage report:** every section is marked Covered, Condensed, Needs review, Unreadable or Not processed.
- **Arabic and English curricula:** explanations follow your language, and technical terms stay in the lecture's language, because that is what the exam uses. An English lecture requested in English gives an all-English summary, and an Arabic lecture requested in Arabic gives an all-Arabic one. Ask for a specific language to override this.
- **Formulas:** copied with their symbols, units and conditions. Unreadable equations are flagged, not guessed.
- **Tables and diagrams:** explained when the environment can view pages visually.
- **Contradictions:** both statements are shown, with their locations.
- **Several lectures:** one summary each, plus a combined one on request.
- **On request only:** flashcards, MCQs, essay questions, checklists and glossaries.

### Install in Claude.ai

1. **Enable code execution and file creation.** Go to Settings > Capabilities and turn on **Code execution and file creation** (it may appear as *Create and edit files*). On Team and Enterprise plans, an admin may need to enable this and Skills.
2. **Download the Skill.** Open [mojarreb-study-summarizer-v1.1.0.zip](dist/mojarreb-study-summarizer-v1.1.0.zip) and click *Download raw file*. Do not unzip it.
   > ⚠️ Do not use the green **Code > Download ZIP** button. It downloads the whole repository, which will not work as a Skill.
3. **Upload it** through whichever route your account shows:
   - **Plugins > Add > Upload plugin**
   - **Customize > Skills > + > Create skill > Upload a skill**
4. **Check that the Skill is switched on**, start a new chat, attach a lecture and write "Summarize this lecture".

Publishing this repository does not install the Skill for anyone. Each person uploads the ZIP to their own account.

Button names follow the [official help page](https://support.claude.com/en/articles/12512180-use-skills-in-claude) as of December 2026 and may change.

**Claude Code:** copy `skill/mojarreb-study-summarizer` into `~/.claude/skills/`.

**Another AI assistant:** paste [PORTABLE_PROMPT.md](PORTABLE_PROMPT.md) into the chat manually.

### Usage examples

- "Summarize this lecture."
- "Create a detailed summary."
- "Extract the important formulas."
- "Compare these two lectures."
- "Make 15 flashcards from chapter 3."

Full examples from real runs: [physiology](examples/physiology-example.md), [engineering](examples/engineering-example.md), [humanities](examples/humanities-example.md), [Arabic law](examples/arabic-law-example.md). See also the [test cases](examples/test-cases.md).

### Supported formats and limitations

| Format | Notes |
|---|---|
| PDF | Selectable text works best. Scans depend on image quality |
| PPTX | Text inside images may be missed |
| DOCX | Some equations and text boxes may be dropped |
| TXT, Markdown | No page numbers, so headings are cited |
| Images | Photograph the whole page in good light |

- File and image reading depends on what Claude supports in your account. The Skill adds no reading ability of its own.
- Very long files may be handled in stages. The report shows where it stopped.
- File size and message limits depend on your plan.

**Important:** summaries are AI-generated and can contain mistakes. They help with organization, understanding and revision, and do not replace the original source. Check important formulas and values against your lecture.

### Updating

1. Read [CHANGELOG.md](CHANGELOG.md).
2. Delete the old version from your skills list.
3. Download the newest ZIP from `dist` and upload it the same way.

### Reporting issues

Open an issue in this repository's **Issues** tab with the subject, file format, your request and what went wrong. Do not upload files you have no right to share, or personal data.

### License

[MIT](LICENSE). You may use, modify and share this project if you keep the copyright notice: **Mohamed El Saqa | Mojarreb**.

This is an independent project and not an official Anthropic product.
