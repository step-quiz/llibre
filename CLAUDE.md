# CLAUDE.md — llibre

<!-- regles-comunes:inici -->
## Regles comunes de Step Quiz

*Aquest bloc és igual a tots els repositoris de `step-quiz`. Les regles específiques d'aquest
repositori, si n'hi ha més avall, manen sobre aquestes quan diuen una altra cosa.*

- **Llengua.** Parla amb l'usuari en català. Tot el que veu l'alumnat, també en català.
- **L'usuari.** David, llicenciat en Matemàtiques i professor d'ESO i Batxillerat a Catalunya.
  Programa en C i dissenya algorismes; d'HTML, CSS, JS, Git, GitHub, Codespaces i LaTeX en sap
  el que cal per fer-los servir, no més. Quan hagi de fer alguna cosa (pull, push, commit, pujar
  un ZIP, compilar…), dona-li els passos numerats, amb les ordres o els textos per copiar i
  enganxar, i explica què fa cada pas.
- **ZIP.** Els ZIP que lliuris, l'usuari els puja a `_uploads/` (GitHub → `_uploads/` →
  *Add file* → *Upload files*), i el workflow `unzip-upload.yml` els descomprimeix a l'arrel i en
  fa commit. Per tant, les rutes de dins del ZIP comencen a l'arrel del repositori (`js/app.js`,
  no `projecte/js/app.js`): cap carpeta que ho contingui tot. El que hi hagi a `.github/` s'ignora;
  els workflows es canvien des del web de GitHub.
- **Publicació.** Els webs es publiquen amb Cloudflare Pages a cada commit de `main`. Cap missatge
  de commit pot portar `[skip ci]`, `[ci skip]` ni `[cf-pages-skip]`, tampoc els dels workflows
  que desen fitxers generats: Cloudflare no publicaria aquell commit.
- **Webs estàtiques.** HTML, CSS i JavaScript sense compilació ni servidor, si aquest repositori
  no diu el contrari. Cap dada personal de l'alumnat en un repositori públic.
- **Documentació.** Si canvies el comportament, posa al dia el README i els documents que el
  descriuen en el mateix commit. Si el codi i un document no coincideixen, el que s'ha
  d'arreglar és el document.
- **Proves.** Abans de lliurar res, passa les proves del repositori i digues-ne el resultat.
<!-- regles-comunes:fi -->

## This repository

**ESO textbook — PDF viewer.** The block above is shared verbatim by every `step-quiz` repo (kept in
Catalan so that it stays identical); this section is specific and wins on conflict.

Read first: [`README.md`](README.md) (technical reference) and [`NOVETATS.md`](NOVETATS.md) (changelog;
add an entry for every change).

Invariants:

1. Never edit anything under `contingut/` or the counts in `index.html` by hand: change the `.tex` in
   Overleaf and run `eines/sync.py`.
2. Never publish a written test. No `\horatitol` in a test file, not even in a comment.
3. Course ids and activity numbers are public URLs used by `repas` and `recu`. If an activity is
   renumbered, update `repas/data/teoria.json` and `recu` (`tools/llibre_des_del_web.py`,
   `PER_REPASSAR`).
4. The site opens without solutions; the PDFs must still contain them (`\solucionstrue` in
   `sync.py`).
5. `_font/` is git-ignored and must stay out of commits and ZIPs.
6. ZIPs for `_uploads/` must stay under 25 MB (GitHub web upload limit): split by course.
7. User-facing text is Catalan.

Tests (from the root): `python3 eines/test_sync.py`. The viewer has none: open the pages in a browser
at desktop width and at 390 px.
