# Output templates

These are starting points. Drop headings that have no content, rename them to suit the subject, and never pad a section to fill the template. Headings follow the language of the summary; the Arabic headings below have direct English equivalents.

## Contents

1. Header
2. Detailed Summary
3. Revision Summary
4. Quick Review
5. Glossary
6. Comparison table
7. Formula sheet
8. Coverage report
9. Combined summary
10. Optional outputs
11. DOCX and PDF

## 1. Header

```markdown
# [Lecture title]
**المادة:** ... | **نوع الملخص:** ملخص مراجعة | **المصدر:** [file name, pages or slides]
```

English: `**Subject:** ... | **Mode:** Revision Summary | **Source:** ...`

Leave out a field you cannot determine. If something important was unreadable or contradictory, say so in one line directly under the header, so the student sees it before studying.

## 2. Detailed Summary

```markdown
## الفكرة العامة
[What the lecture is about and how its parts connect, in 3-5 sentences]

## 1. [Section title] (ص 2-4)
**الفكرة:** [the idea in plain words]
[Explanation, linking it to what came before]

**خطوات العملية:**
1. ...

**مثال من المحاضرة:** ...
**استثناءات وشروط:** ...

> **إضافة توضيحية (ليست من المصدر):** [optional]

## المصطلحات
## تقرير التغطية
```

## 3. Revision Summary

```markdown
## أهم النقاط
- [3-7 points that carry the lecture]

## 1. [Section title] (ص 2-4)
- **[Term (المعنى)]:** definition
- [Key point]
- ⚠️ **استثناء:** ...

## القوانين
## المقارنات
## المصطلحات
## تقرير التغطية
```

Put formulas, comparisons and terms inside their sections when there are only a few. Collect them at the end when there are many. Do not repeat them in both places.

## 4. Quick Review

```markdown
## الأساسيات
- ...
## القوانين
## فروق مهمة
## ⚠️ استثناءات وتحذيرات
## تقرير التغطية

> المراجعة السريعة دي للتذكير قبل الامتحان، ومش بديل عن مذاكرة المصدر الأصلي.
```

Aim for one or two screens for a normal lecture. Use short bullets, but keep every condition and unit. The coverage report can be compact: one line for the covered sections, and full rows only for the rest.

## 5. Glossary

| Term | المعنى بالعربية | Definition from the source | Location |
|---|---|---|---|
| Depolarization | إزالة الاستقطاب | ... | slide 6 |

The table above suits an English lecture. For an Arabic lecture, use `المصطلح | التعريف من المصدر | المكان`, and add an English column only if the lecture gives English terms or the student asks. For an English-speaking student, use `Term | Definition | Location`.

Include terms the student needs to know for this material, not every English word.

## 6. Comparison table

| وجه المقارنة | [Concept A] | [Concept B] |
|---|---|---|
| التعريف | | |
| الخصائص | | |
| مثال | | |

**الفرق الأساسي:** [one sentence]
**التشابه:** [one sentence, if relevant]

Use a table when two or more concepts share several comparable attributes. For a single difference, a sentence is clearer. If the source is silent on an attribute, write "غير مذكور في المصدر" or drop the row. Do not fill it from general knowledge.

## 7. Formula sheet

Per formula:

```markdown
**[Name]** (ص 5)

$$V(t) = V_0 e^{-t/RC}$$

| الرمز | المعنى | الوحدة |
|---|---|---|
| V₀ | ... | V |

**الشروط:** ...
```

Keep equations on their own line and outside Arabic sentences. Mixed directions can visually reorder symbols and change what the student reads. For short values inside a sentence or table cell, such as -70 mV, Na+ or Ca2+, add the left-to-right mark described in `SKILL.md`.

## 8. Coverage report

```markdown
## تقرير التغطية
| القسم | المكان | الحالة | ملاحظات |
|---|---|---|---|
| Resting potential | شرائح 3-5 | مغطى | |
| Worked examples | شرائح 12-14 | مختصر | المثال الثاني غير مذكور |
| Figure 3 | شريحة 9 | غير مقروء | الصورة غير واضحة |

**محتاج ترجع له بنفسك:** [the specific places, or omit this line]
```

English columns: Section, Location, Status, Notes. Last line: **Check these yourself:**

- Rows come from the structure map, so a section missing from the summary still has a row.
- For a long document, group consecutive Covered sections. Never group the other statuses.

## 9. Combined summary

```markdown
# ملخص مجمّع: [subject]
## المحاضرات المشمولة
| المحاضرة | الملف | الحالة |
## المحاور المشتركة
### [Theme]
- [Point] (محاضرة 1)
## اختلافات بين المحاضرات
## ما لم تتم معالجته
```

## 10. Optional outputs

Produce these only on request, from the source only. Attach a location to each item when you can, so that answers can be checked.

- **Flashcards:** a two-column table, question and answer, one fact per card.
- **MCQs:** four options, one clearly correct, distractors taken from real confusions in the material. Put answers with a brief reason after all the questions, so the student can test themselves first.
- **Essay questions:** the question, then the points a good answer should include.
- **Practice problems:** if you change numbers from a source example, say the problem is new, and solve it step by step.
- **Revision checklist:** `- [ ]` items phrased as abilities, such as "Can explain why...".

Do not say or imply that any question will appear in the exam.

## 11. DOCX and PDF

Create these only when asked, and only if the environment can create files.

- Arabic documents: right-to-left paragraphs and tables, right-aligned text, and a font that supports Arabic.
- Keep equations and English terms left-to-right inside the Arabic text.
- After creating the file, open or render it and check that Arabic letters are joined and in the correct order, tables fit the page, and equations are intact.
- If file creation is unavailable or fails, say so and give the Markdown version.
