# llibre — ESO mathematics textbook viewer (technical reference)

Static site (plain HTML/CSS/JS, no build step, no server) that serves the ESO mathematics textbook
of INS Miquel Tarradell at any granularity: a whole course, a teaching unit, or any combination of
activities, merged into one PDF in the browser. Published at <https://llibre.step-quiz.net>
(Cloudflare Pages, on every commit to `main`).

The content is NOT authored here. The single source of truth is a LaTeX project edited in Overleaf
(not in this repo); `eines/sync.py` compiles it and writes everything under `contingut/`.

- Change history: [`NOVETATS.md`](NOVETATS.md)
- Rules for agents: [`CLAUDE.md`](CLAUDE.md)

## 1. Published content

| Course id | UI name | Units | Activities |
|---|---|---|---|
| `1eso` | 1r ESO | 8 | 76 + course index |
| `2eso` | 2n ESO | 6 | 54 + course index |
| `3eso` | 3r ESO | 6 | 55 + course index |
| `4eso-apl` | 4t ESO A (Matemàtiques Aplicades) | 11 | 72 + course index |
| `4eso` | 4t ESO B (Matemàtiques Acadèmiques) | 10 | 67 + course index |

Course ids are part of public URLs (`4eso.html#ud5-4`): never rename them, even though the UI says
A / B. External consumers: `repas` (`data/teoria.json`, checked by its `tests/teoria.test.js`) and
`recu` («Per repassar» lines, `tools/llibre/*.json`). Renumbering an activity breaks them: update
both repos.

**Written tests are never published** (teacher's decision, 2026-10-30): their `.tex` has no
`\horatitol` and `sync.py` skips every file without it. The adapted tests (`1eso-ud2-11a.tex`,
`1eso-ud3-12a.tex`) are skipped as well, because their file name does not match `ud(\d+)-(\d+).tex`.
Never write `\horatitol` in a test, not even in a comment.

## 2. Layout

```
index.html                   course selector
1eso.html … 4eso-apl.html    define window.COURSE and load the app (one per course)
assets/css/                  tokens, layout, components, index, viewer, responsive (breakpoint 820 px)
assets/js/utils.js           escHtml, fetchJson
assets/js/course-tree.js     unit → activity tree with tri-state checkboxes
assets/js/pdf-merge.js       mergeSelected(urls, pageLimits) → Blob (pdf-lib)
assets/js/app.js             entry point of every course page
assets/lib/pdf-lib.min.js    vendored, no CDN
contingut/{course}/course.json        GENERATED: titles and subtitles
contingut/{course}/numeracio.json     GENERATED: first/last exercise number per activity (used by sync.py only)
contingut/{course}/pdfs/*.pdf         GENERATED: one PDF per activity + {course}-index.pdf
contingut/{course}/pdfs/manifest.json GENERATED: existing PDFs and first page of the solutions
eines/sync.py                LaTeX → site
eines/test_sync.py           tests of sync.py and of the published data
.devcontainer/               Codespace with LaTeX
_font/                       local copy of the Overleaf source (git-ignored; never commit it)
_uploads/                    ZIPs dropped here are extracted at the root by unzip-upload.yml
```

Adding a course = one new HTML page (copy one, change `window.COURSE`) + `contingut/{course}/`.

## 3. Viewer behaviour

- Deep links: `#udU` expands a unit, `#udU-A` opens an activity. Without a hash, the last view
  stored in the browser is restored; on a first visit the page shows the grid of units
  (`renderUnitats`), not a PDF.
- **Solutions are off by default.** `localStorage['llibre:sol'] === 'on'` is the only state that
  shows them; button «Amb solucions». With solutions off, the viewer, the selection and the
  download drop the pages from `manifest.solucions[file]` to the end. This is a default, not a
  protection: the PDFs on the server carry the teacher sheet.
- `pdf-merge.js` fetches with `cache: 'no-cache'` (revalidation). With `force-cache`, returning
  visitors mixed an old PDF with the new solutions page number.
- Below 820 px only one panel is visible (`#app[data-panell="llista|visor"]`, `mostraPanell()`):
  opening an activity hides the list; «Unitats» brings it back. A large «Obrir el PDF» link covers
  phones that do not render PDFs inside an iframe.
- Download names: whole course `{prefix}-complet.pdf`, whole unit `{prefix}-ud{N}.pdf`, otherwise
  `{prefix}-seleccio.pdf`.

## 4. Data contracts

`course.json`: `{course, label, pdfPrefix, indexPdf|null, units:[{num, title, activities:[{num, title, subtitle}]}]}`.

`pdfs/manifest.json`: `{"pdfs":[…], "solucions":{"2eso-ud1-1.pdf": 4, …}}`; `solucions` = 1-based
page where «Full del professorat — Solucions» starts (found with pypdf). Nothing else is probed over
the network.

## 5. Publishing: `eines/sync.py`

Run it in a GitHub Codespace of this repo (LaTeX included). Overleaf → **Download → Source**, unzip
into `_font/`, then:

```bash
python3 eines/sync.py 1eso --check   --font _font               # what the .tex has and what is unpublished
python3 eines/sync.py 1eso --compile --font _font               # compile and update the metadata
python3 eines/sync.py 1eso --compile --ud 3 --font _font        # one unit
python3 eines/sync.py 1eso --compile --act 3.2 3.5 --font _font # some activities
python3 eines/sync.py 1eso --index   --font _font               # index-1eso.tex → 1eso-index.pdf
python3 eines/test_sync.py
```

- A failed activity never replaces its published PDF. If the number of exercises of an activity
  changes, the following ones of the unit are recompiled (`unit.activity.exercise` numbering).
- `defs.tex`, `headers.tex`, `quadern.tex` and `numeracio.tex` are shared: any change there means
  recompiling the five courses.
- `sync.py` compiles with `\newif\ifsolucions \solucionstrue`. `defs.tex` hides the solutions
  unless the document sets that switch; without the line, the site loses every solution. After a
  compile, `sense_full_de_solucions()` prints a `!!` warning if a PDF lost its teacher sheet, and
  `test_sync.py` fails.
- Titles come from `\horatitol{…}{…}` (nested braces supported; math turned into text:
  `\mathbb{N}` → ℕ, `x^2` → x²).
- `--import-zip ZIP` copies an Overleaf export into the source and lists the changed files.
  `--main` + `--split PDF` is the route without local LaTeX. The English course (`4eso-eng`) is
  not published.

One PDF by hand, from the root of the LaTeX source:

```bash
cat > _tmp.tex <<'TEX'
\documentclass[11pt,a4paper]{article}
\newif\ifsolucions \solucionstrue
\input{headers.tex}
\input{defs.tex}
\begin{document}
\mostra{2eso}{3}{4}
\end{document}
TEX
pdflatex -interaction=batchmode -halt-on-error _tmp.tex
```

## 6. Tests

`python3 eines/test_sync.py` needs only Python (with `pypdf` it also checks the solution pages).
Compilation is mocked: numbering, manifest, `course.json`, the counts in `index.html`, the teacher
sheet of every activity and the consistency of everything published. There is no CI and the viewer
has no automatic tests: check it in a browser at desktop width and at 390 px.

<!-- atribucio-centre:inici -->

---

Material desenvolupat per **David Arso Civil** per al Departament de Matemàtiques de l'INS Miquel Tarradell.
Contingut sota CC BY-NC-SA 4.0, codi sota llicència MIT. Vegeu [`LLICENCIA.md`](LLICENCIA.md).

<!-- atribucio-centre:final -->
