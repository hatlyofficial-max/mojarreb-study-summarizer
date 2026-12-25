# Summarization workflow

Detailed procedures for the harder cases: several files, long documents, scans, equations and figures. For a short, clean lecture the workflow in `SKILL.md` is enough.

## Contents

1. Inventory
2. Reading each format
3. Building the structure map
4. Extracting content
5. Equations
6. Diagrams, charts and tables
7. Long documents
8. Several files
9. Narrow requests

## 1. Inventory

List what you have before reading in depth:

| File | Format | Title or topic | Length | Readable? |
|---|---|---|---|---|

- Open every file. A file name is not evidence of its content.
- Compare the amount of extracted text with the number of pages. Many pages with little text usually means a scan or image-based slides.
- If the student mentions a file you cannot see, say it is missing.
- Show the inventory to the student only when there are several files or something failed. Otherwise keep it for yourself.

## 2. Reading each format

Use whatever reading tools the environment has. None of them is required, and none should be installed for this skill.

| Format | What usually goes wrong | What to do |
|---|---|---|
| PDF with text | Columns merge, superscripts flatten (`x²` becomes `x2`), figures vanish | View the page as an image wherever equations, tables or figures matter |
| Scanned PDF, photos | Little or no text layer, blur, cropped edges, handwriting | Read visually, page by page, and record what is not legible |
| PPTX | Speaker notes, grouped shapes and text inside images are missed | Check the notes and embedded images as well as slide text |
| DOCX | Equations, text boxes, footnotes and comments are dropped | Check these separately |
| TXT, Markdown | No page numbers | Cite headings |

Extracted Arabic text can come out reversed, with disconnected or missing letters, or with table columns in the opposite order. If a sentence does not read naturally, view the page as an image instead of repairing the words by guesswork.

If a format cannot be opened, say so and suggest one practical alternative: export to PDF, paste the text, or send clear photos of the pages.

If the environment shows you only text and the document clearly refers to figures ("see the diagram below"), report those figures as **Not processed**. Do not describe them from the surrounding text as if you had seen them.

## 3. Building the structure map

One row per section, or per group of slides on the same point:

| # | Section | Location | Contains |
|---|---|---|---|
| 1 | Resting membrane potential | slides 3-5 | definition, 1 equation, 1 table |

- Record tables, figures, equations and worked examples as separate items. They are the easiest things to lose.
- Include footnotes, "note" boxes and end-of-lecture summaries. Lecturers put exceptions there.
- PDF page and printed page numbers can differ. Choose one, say which, and stay with it.
- If the document has no headings, divide it by topic and mark those titles as yours.

## 4. Extracting content

Go through the map in order. In each section look for:

- definitions, concepts and main arguments
- facts, values, dates and sequences
- formulas and their conditions
- processes and mechanisms, in their original order
- classifications, with every member of the list
- comparisons, stated or implied
- examples, and what each one demonstrates
- conditions, exceptions, warnings, and words such as *only*, *unless*, *except*, *usually*

Keep qualifiers. "Usually increases" and "increases" are different claims.

When the lecturer signals importance ("remember", "very important", "exam"), carry the emphasis over and attribute it to the lecture. Do not predict exam questions on your own.

Merge repeated content into one place, but check first that the second mention adds no condition.

## 5. Equations

For each equation give:

1. the equation exactly as in the source, on its own line
2. each variable with its meaning and unit, as given in the source
3. the conditions and assumptions under which it holds
4. the derivation steps, if the source derives it and the mode is Detailed; otherwise a line saying where the derivation is

If the source does not define a variable or unit, say so, or supply it under the added-explanation label.

Check symbols visually. Extraction often confuses `l`, `1` and `I`; `ρ` and `p`; `ν` and `v`; and drops minus signs and exponents. If you cannot settle a symbol, mark the equation unreadable and give its location.

If a formula looks wrong, for example its units do not balance or a worked example contradicts it, keep the source version and add a flag:

> ⚠️ **Check with your lecturer:** the slide gives X, but the worked example on slide 9 uses Y.

Use LaTeX where it renders, and plain Unicode otherwise. Stay consistent.

## 6. Diagrams, charts and tables

For each important visual, state:

- what it represents, and its number or location
- the main components and labels you can read
- the relationship, direction or order it shows
- values you can read off it; when you estimate from an axis, write "about"

Then give the point the student should take from it. Skip decorative images.

Rebuild a source table as a table. Keep units in the header, and keep empty cells empty. If a cell is illegible, mark that cell instead of dropping the row.

## 7. Long documents

Treat a document as long when you cannot hold all of it in detail at once.

1. Read the table of contents and headings, and build the whole map first.
2. Divide the map into batches along section boundaries.
3. For each batch: read, summarize, then update the status of those sections straight away.
4. Before the final pass, look for map rows with no status. Those are the gaps.
5. Audit against the map, reopening the source for any section you no longer remember in detail.

Give later sections the same care as early ones. The common failure is a rich beginning and a thin end.

If one reply cannot hold it all, deliver complete sections and finish with:

> Completed: sections 1-9. **Not processed:** sections 10-16 (pages 61-104). Say "continue" and I will start from section 10.

Never present a summary of the opening pages as a summary of the document.

## 8. Several files

1. Inventory all files and settle their order from titles or numbering. If the order is unclear, keep the upload order and say so.
2. Summarize each file under its own title, with its own coverage rows.
3. Note concepts that recur. Explain each once, where it is treated most fully, and refer to it from the others.
4. If two lectures define something differently, flag it with both locations.
5. Write a combined summary only after the individual ones exist. Build it around themes, and keep the lecture name beside each point.

For "compare these two lectures", lead with a comparison: shared topics, differences in definition or approach, and what appears in only one of them. Individual full summaries are not needed unless asked for.

## 9. Narrow requests

| Request | Deliver |
|---|---|
| Extract the formulas | Every formula, with variables, units, conditions and location |
| Explain the difficult concepts | The hardest few concepts in Detailed style, and why they are hard |
| Make a glossary | Term, Arabic meaning, definition from the source, location |
| Compare X and Y | One comparison table and the key distinction in a sentence |

Finish with one line naming the parts you searched and anything unreadable. No full coverage report is needed.
