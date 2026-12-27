# Vault rules (for AI agents)

This is Sacha's Obsidian vault. Follow these rules for every note you create or edit.

## Layout

```
_Inbox/          unsorted captures; put a note here when unsure where it goes
_Templates/      note templates; copy the matching one
_Attachments/    all images / PDFs / binaries
_Archive/        finished courses or projects; keep their original path (_Archive/EPFL/HUM-125/)
EPFL/<CODE>/     one folder per course, named by course code (PHYS-201)
  _<CODE>.md     course index
  Lectures/  Summaries/  Exercises/  Exams/  Project/   (create only when needed)
ERT/<Subsystem>/<Project>/    EPFL Rocket Team, e.g. ERT/Test/G2/
  _<Project>.md  project index
  NN_Topic.md    numbered working docs
  _Archive/      superseded docs of this project
Private/<Project>/            personal projects (Homelab, TeroSystem, ...)
  _<Project>.md  project index + numbered docs + optional _Archive/
```

A `_` prefix means a system or meta file/folder, not content.

## Naming

- Ordered docs (lectures, series, project chapters): `NN_Title_With_Underscores.md`, e.g. `05_Magnetostatique.md`, `Serie_03.md`.
- Multi-lecture notes: `05-06_Electrostatique.md`.
- Unordered reference notes: `Title.md` (e.g. `Services.md`).
- Logs / dated notes: `YYYY-MM-DD_Topic.md`.
- Never put dates in other filenames. Filenames must be unique vault-wide, because wikilinks resolve by name.
- Folders are in English. A note's content and filename use the language of the course or project (French courses get French notes; ERT is English).

## Frontmatter (required on every note)

```yaml
---
type: lecture | summary | exercise | exam | project | doc | reference | log | inbox
area: EPFL | ERT | Private
course: PHYS-201        # EPFL notes; use `project: G2` for ERT/Private
status: draft | active | done | archived
date: YYYY-MM-DD        # created
updated: YYYY-MM-DD     # set to today on every edit
source: []              # PDFs, URLs used
tags: []                # topics only, lowercase-hyphenated; never folder/course names
---
```

Extra fields are allowed when useful (e.g. `lectures: [5, 6]`).

## Writing style

- Start the body with a single `# H1` title, then a `> [!info]` callout giving the scope or purpose.
- Callouts: `[!info]` scope, `[!tip]` intuition, `[!warning]` traps/pitfalls, `[!example]` worked examples.
- Math: `$inline$` and `$$block$$`. Specs and comparisons go in tables. Code goes in fenced blocks with a language.
- Use wikilinks by name (`[[05-06_Electrostatique]]`), never by path. Link key concepts.
- Be dense and precise; no filler, no restating the prompt.
- Every new note gets a link from its course or project index (`_<CODE>.md` / `_<Project>.md`).

## Exam-prep workflow for an EPFL course (reference: `_Archive/EPFL/EE-110/`)

When asked to turn a course's material (usually PDFs in `~/Downloads`) into full exam-revision notes:

1. **Inventory first.** List every file with its page count and extracted words (`pdftotext -layout`, `pdfinfo`). Drop exact duplicates (`cmp`). Read the exam directive and the schedule first: they define the examined scope, the exclusions, the format and the grading.
2. **Ask before writing.** Ask about note language (default: the course's language, English terms in parentheses), structure, depth for image-only slides, and copying the PDFs.
3. **Copy sources** to `_Attachments/<CODE>/` (never move or delete from Downloads). Put the attachment filenames in each note's `source:`.
4. **Extract everything.** Slides are often image-only. Render them with `pdftoppm -r 75` and tile 4 per image (`montage -tile 2x2`) in the scratchpad. Split the decks across parallel subagents that write raw extractions to the scratchpad. Each subagent must read every image, and you must check its report on how many images it read. Use separate subagents for the course notes and for exercises, past exams and labs (render exam pages as images, since figures and overlines get lost in text extraction).
5. **Synthesize by topic**, not by file. Write `Summaries/NN_Topic.md` (type `summary`, `lectures: [...]`), each with: scope (which lectures and chapters, what is excluded), definitions and formulas, tables, worked `[!example]`s, and a closing `[!warning]` traps section. Re-derive anything a subagent flagged as uncertain, and fix arithmetic yourself.
6. **Exam layer:**
   - `Exams/Guide_Examen_<CODE>.md`: logistics, examined scope and exclusions, format and grading inferred from past exams, step-by-step methods per question type, traps, a checklist, and an "instructions for an AI tutor" section.
   - `Exams/Examen_Type_<YEAR>_Corrige.md`: past exam restated with full solutions; flag typos in the official solution.
   - `Exercises/Catalogue_Exercices.md`: exercises grouped by question type, with one solved example per type.
7. **Course index** `_<CODE>.md`: info table (prof, schedule, exam, grading, tools, sources), then links to every note grouped under Summaries, Exercises and Exams, plus the exclusions.
8. **Verify:** every `[[link]]` resolves, filenames are unique vault-wide, and frontmatter is complete.

## Exercise notation in To Do lists

Applies to every course index `_<CODE>.md` and to the exercise tables in summaries.

| Mark | Meaning | Who sets it |
|---|---|---|
| 🔴 | Exercise Sacha **failed** and must redo | Sacha only. Agents never add, move or remove it, and never use it for priority or exam relevance |
| *italics* (`*Ex 3.2*`) | Optional, not mandatory: do at the end | Agents, when the course or series marks it optional |
| ⭐ | Suggested first priority (exam-type) | Agents, sparingly (a short list, or it stops helping) |

- Keep existing checkboxes and marks when editing an index.

## Commands

- **`Sort`** (e.g. `@AGENTS.md Sort`): sort `_Inbox/` (leave `_Inbox.md` in place):
  1. Move images, PDFs and binaries to `_Attachments/` (or `_Attachments/<CODE>/` for course material) and keep embeds working.
  2. Route each note to its target folder (`EPFL/<CODE>/`, `ERT/<Subsystem>/<Project>/`, `Private/<Project>/`), creating missing course/project folders and `_<CODE>.md` / `_<Project>.md` indexes from `_Templates/` when needed. Leave genuinely ambiguous items in `_Inbox/` and ask.
  3. Enforce naming, unique filenames, required frontmatter (`updated:` set to today), single `# H1`, `> [!info]` callout, `[[name]]` wikilinks (never paths), and add a link from the course or project index (`_<CODE>.md` / `_<Project>.md`).
  4. Never delete notes; archive finished or superseded items per Lifecycle.
  5. Summarize every move/edit concisely and ask about anything ambiguous.

- **Course guides:** before any summary work on a course, read `EPFL/<CODE>/_Guide_Summaries_<CODE>.md` if it exists. It holds the exam facts, exclusions, sources, note structure and method, and overrides the generic steps below (including "one note per chapter" and the `pdftotext` route). The existing notes in `Summaries/` are the structure to match. "Do the summaries of <part> of <CODE> like the first part" is then a complete request.

- **`Summary <CODE> <source files...> [chapters/scope]`** (e.g. `@AGENTS.md Summary MATH-203 _Attachments/MATH-203/Book.pdf ch 1-8`): turn the given sources into learning summaries, one note per chapter, for exam study. Don't ask questions; pick sensible defaults and report them at the end.
  1. **Inventory:** `pdfinfo`, then `pdftotext` (drop the repeated copyright and header lines) into the scratchpad. Find the chapter page ranges and split the text into one `chN.txt` file per chapter. If pages are image-only, render them (`pdftoppm -r 75`, `montage -tile 2x2`) instead. Copy any source not yet in `_Attachments/<CODE>/` there.
  2. **Spec once:** write one `SPEC.md` in the scratchpad with the exact filenames (`Summaries/NN_Titre.md`, so cross-links can be written before the notes exist), the frontmatter (`type: summary`, `chapters: [N]`, `source:`), the language (the course's language, English terms in parentheses), and the sections: Intuition (`[!tip]`), Définitions & formules (precise hypotheses, cite the book's numbering, use tables), Méthode (step-by-step recipes), Exemples (3-6 fully worked `[!example]`s from the book's examples and solutions; no exercise lists), Réflexes QCM, a closing `[!warning]` Pièges, and Liens.
  3. **Write the notes:** write one or two chapters yourself. For more, run parallel `sonnet` subagents, about 2 chapters each, all pointed at `SPEC.md`, and keep the deep work for yourself.
  4. **Review:** check every formula, sign and orientation convention against the PDF (re-derive anything a subagent flagged as uncertain), check that frontmatter is complete and that `[[links]]` resolve, and fix anything wrong directly in the notes.
  5. **Index:** link every note under `## Summaries` in `_<CODE>.md`.

## Lifecycle

- Never delete a note; archive it instead.
- Superseded note: move it to the project's `_Archive/` and set `status: archived`.
- Finished course or project: move the whole folder to the root `_Archive/` keeping its path, set the index to `status: archived`.
- When unsure where a note belongs, create it in `_Inbox/` with `type: inbox` and say so.
