---
type: reference
area: EPFL
course: MICRO-200
status: active
date: 2026-12-23
updated: 2026-12-24
source: []
tags: [methode, examen]
---

# Guide pour les résumés MICRO-200

> [!info] Scope
> Instructions for an AI agent. A request such as "do the summaries of the Henein part of MICRO-200, same structure as the first part" is complete with this file, the vault `AGENTS.md` and the notes already in `Summaries/`. Index: [[_MICRO-200]].

## State

| Part | Weeks | Notes | State |
|---|---|---|---|
| Briand (structures) | 1-5 | 00_Formulaire_CdM_Briand, 01-07 | done |
| Karampinos (beams) | 6-10 | 00_Formulaire_CdM_Karampinos, 08-15 | done |
| Henein (mechanisms) | 10-14 | 00_Formulaire_CdM_Henein, 16-22, 23 (roulements, optional) | done |

All three parts are done (2026-12-24). The Henein series and exam PDFs hold solutions only: problem data in notes 16-23 marked « donnée reconstituée » were deduced from the solutions; replace them if the statements are added to `_Attachments/`.

## Exam

- One final exam, 20.01.2027, 3 h, 100 % of the grade, three parts worth 1/3 each.
- One handwritten A4, both sides, per course part.
- Format (QCM or open) **not announced**. Sacha expects QCM. Briand mid-semester exams 2022-2024 are open analytical problems. So are Karampinos 2022 and 2025, and Henein January 2026. So every note gives both: step-by-step analytical methods and QCM reflexes.
- Moodle says example exams with solutions are in its final sections; the ones provided are in each part's `Examens/` folder.

## Scope exclusions (quoted by Sacha from the course)

| Topic | Rule | Where |
|---|---|---|
| Accouplements | « La partie de accouplement est exclue de la matière de l'examen de janvier 2027 » | `Transmissions-EPFL2024.pdf`, Partie II, PDF p. 41-58 (includes clutches). Parts I, III, IV stay |
| Engrenages | « les slides 14 à 34 sont pour votre culture générale [...] hors révision pour l'examen » | `Engrenages_partie_02_2023.pdf`, printed slides 14-34 = PDF p. 13-33 |
| Guidages flexibles, technologie | « Cette partie sera traitée au semestre de printemps », not in the January exam (the quoted text says 2025) | manufacturing technology of flexures; the slide itself was not located in the PDFs |
| Involute equations | marked "pas à l'examen" | `Engrenages_partie_01_2023.pdf`, p. 20 |

Excluded content: at most one line saying it is excluded, no summary. Skip exercises that only train it. Before writing, search the slides for other such remarks ("culture générale", "pas à l'examen", "exclu").

**Roulements are optional** (Sacha, 2026-12-23): not in the 2026 programme (14 weeks; its sheet is numbered Série 15). Treat as not mandatory. In the Henein part, do it last, keep the note short, list it and its exercises in *italics* in the To Do, and leave it out of the formulaire.

## Sources (`_Attachments/MICRO-200/`)

- `00_General/`: programme, organisation, intro, `Quiz CdM Parties 1_2.pdf` (parts 1 and 2 only).
- `02_Karampinos_Flexion/`: Slides 6a-10a, Series 6a-9c, Examens (2022 flambage, 2025 handwritten), Livre `Chap5 Stress-in-Beams`. The course says this part is in English; the slides decide the terms.
- `03_Henein_Mecanismes/`: Slides `Ressorts_Henein_11`, `Flex_1-4`, `Transmissions`, `Engrenages_partie_01-02`, `Roulements`; Series `SOL_RES` (10), `SOL_GUIF` (11), `SOL_TRA` (12), `SOL_ENG` (13), `SOL_ROU` (15); Examens `SOL_TE18`, `SOL_TE26_light`; Livre (Henein, flexures; Clavel polycopié, image only, 303 p.): consult for gaps, do not summarise whole.
- Locked PDFs: password `cdm_2023`.

## Method (what worked for Briand)

1. Tooling: no poppler on the host. Make a venv in the scratchpad with `pymupdf`. Copy sources with `mc cp -r`.
2. **Slide equations are images**: MarkItDown and text extraction lose them. Render contact sheets (script below, `2 2 65` = 4 pages per image) and read the images. Text extraction is only for inventory.
3. Read the past exams of the part yourself first; they decide the emphasis.
4. Write a `SPEC.md` in the scratchpad (below), then one `sonnet` subagent per note (about 50-130 slides plus its series). Sacha asked for smaller-model subagents to save tokens. Each agent must read every sheet and report the count, exercises and source errors.
5. Review every note: formulas, signs, numbers, exclusions, links.
6. Write the part's `00`-style formulaire (compact enough for one handwritten A4).
7. Upload to `Summaries/`, then update [[_MICRO-200]] (To Do per chapter with exercises and exams, `## Summaries` links). Fetch the live file first and keep checkboxes and 🔴 marks. Marks: see "Exercise notation" in the vault `AGENTS.md`.
8. Tell Sacha what is missing, what looked wrong in the course material, and what was not checked.

## Note structure (match `01`-`07`)

Language: French, English term in parentheses at first use. Frontmatter: `type: summary`, `area: EPFL`, `course: MICRO-200`, `status`, `date`, `updated`, `lectures: [weeks]`, `source: [PDF names]`, `tags`.

`# NN — Titre`, then `> [!info] Scope` (weeks, PDF pages, series, exam questions, prerequisites), then:

1. `## Intuition` (`> [!tip]`)
2. `## Définitions & formules`: every `###` heading carries week and PDF pages, e.g. `(S5, p. 25-27)`
3. `## Méthodes` (`> [!abstract]` recipes per question type)
4. `## Exemples` (`> [!example]`: all important slide examples, plus typical series or exam problems, analytical expression first)
5. `## Réflexes QCM` (in-class clicker questions with answers, proportionalities, traps)
6. `## À mettre sur le formulaire`
7. `> [!warning] Pièges`
8. `## Exercices de la série` (table: number, topic, what it trains, priority ⭐ / normale / *optionnelle*)
9. `## Liens`

The note must **replace the slides**: detailed, intuitive, every concept covered. Recompute every number; flag source errors in a `[!warning]` with the correct value.

## Render script (`render.py`)

Usage: `python -I render.py <pdf> <out_prefix> <first-last> <cols> <rows> <dpi>`

```python
import pymupdf,sys
d=pymupdf.open(sys.argv[1])
if d.needs_pass: d.authenticate('cdm_2023')
a,b=map(int,sys.argv[3].split('-')); b=min(b,d.page_count)
cols,rows=int(sys.argv[4]),int(sys.argv[5]); dpi=int(sys.argv[6])
pages=list(range(a-1,b)); n=cols*rows
for s in range(0,len(pages),n):
    chunk=pages[s:s+n]; r=d[chunk[0]].rect; W,H=r.width,r.height
    out=pymupdf.open(); pg=out.new_page(width=W*cols,height=H*rows)
    for i,p in enumerate(chunk):
        x,y=(i%cols)*W,(i//cols)*H
        pg.show_pdf_page(pymupdf.Rect(x,y,x+W,y+H),d,p)
        pg.draw_rect(pymupdf.Rect(x,y,x+W,y+H),color=(1,0,0),width=2)
        pg.insert_text((x+5,y+H-6),f"p{p+1}",fontsize=14,color=(1,0,0))
    pg.get_pixmap(dpi=dpi).save(f"{sys.argv[2]}_{chunk[0]+1:03d}.png")
```
