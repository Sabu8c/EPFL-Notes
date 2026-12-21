# Notes

Personal study notes in Markdown, organised as an [Obsidian](https://obsidian.md) vault. This repository holds the EPFL part (BA3 courses and archived ones). See [`EPFL/README.md`](EPFL/README.md) for the course list.

## How to use

1. **Clone** the repo:
   ```bash
   git clone https://github.com/Sabu8c/EPFL-Notes.git
   ```
2. **Open it in Obsidian**: *Open folder as vault* → pick the cloned folder. That's it: no plugin is required.
3. **Navigate** from a course index (`EPFL/<CODE>/_<CODE>.md`), which links every summary, exercise and exam note of the course. Use the graph view and backlinks to move between related notes.

The notes use Obsidian syntax: `[[wikilinks]]`, callouts (`> [!tip]`), and LaTeX math (`$...$`, `$$...$$`). GitHub renders the math and most of the formatting, but **wikilinks and callouts only work properly in Obsidian**.

> Source PDFs (books, slides, past exams) are **not** included, for copyright reasons. Each note lists its sources in the `source:` field of its frontmatter.

## Layout

```
EPFL/<CODE>/       one folder per current course (e.g. MATH-203)
  _<CODE>.md       course index: info, planning, links to every note
  Summaries/       topic summaries for exam revision
  Exercises/  Exams/  Lectures/
_Archive/EPFL/     finished courses, same structure
_Templates/        note templates (summary, lecture, exercise series, ...)
AGENTS.md          rules for AI agents working on the vault (naming, frontmatter, commands)
```

A `_` prefix marks index or system files and folders. Every note starts with YAML frontmatter (`type`, `course`, `status`, `tags`, ...), so you can filter notes with Obsidian search or Dataview.

## Language

Each course's notes are written in the language the course is taught in (mostly French), with English terms in parentheses.
