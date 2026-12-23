# Changelog

Newest first. Counts are published activities (tests are not published). Exercise numbers are
`unit.activity.exercise`; every renumbering invalidates earlier photocopies and external links.

## 2026-12-23 — Solutions off by default, phone layout, all PDFs rebuilt

- **All 324 activities and 5 indexes recompiled** from the LaTeX source of the same date. Content
  changes: degree sign fixed in 1r (it printed as «ř»); prime-factor tree box in 1r 2.3, model
  boxes in 1r 3.6; 1r 2.10 with solutions for the factor tree and the criteria (ex. 3 and 6,
  renumbered); 4t A 3.6 ex. 8 solution matches its statement; developer notes removed from teacher
  sheets; indexes with consistent figures (they state that the book offers, on purpose, more
  sessions than can be taught).
- **Fix: publishing no longer drops the solutions.** `defs.tex` now hides them unless the document
  asks; `sync.py` asks (`\solucionstrue`), warns, and `test_sync.py` fails if a teacher sheet is
  missing.
- **Fix: stale PDFs.** `pdf-merge.js` revalidates (`no-cache`) instead of `force-cache`.
- **Viewer**: opens without solutions (button «Amb solucions», formerly «SOL»); first screen =
  grid of units, not the curricular index; phone layout with one panel at a time and a large
  «Obrir el PDF» button; course menu fits in 390 px.
- **Names**: «4t ESO A» (Aplicades, `4eso-apl`) and «4t ESO B» (Acadèmiques, `4eso`) in the menu,
  in `course.json` and in the page headers of the PDFs. Ids and URLs unchanged.
- Docs rewritten in English.

## 2026-10-30 — 3r reviewed (48 → 55 activities)

Aligned with department units U1–U6 and the *Repartiment* 2026-27.

- New «Repàs de l'examen de la unitat N»: 1.8, 2.9, 3.8, 4.7, 5.12, 6.11 (black and white
  worksheet, first case solved, «Què he après?» grid). New tests (10 questions of 1 point, seven
  twin to the review exercises, three harder).
- New 6.7 «Estudiar una gràfica»; 6.8–6.10 are the former 6.7–6.9.
- Added contents: mixed operations with integers (1.2); rounding before scientific notation (1.4);
  elementary events and Venn diagrams (2.2); similarity ratio below 1 and negative, perimeters and
  areas of similar figures (3.2); vector: modulus, direction, sense, coordinates (4.2); line from a
  point and the slope, parallel lines (6.5).
- Sessions in every header; index rewritten. No gaps in the numbering any more.

## 2026-10-30 — 2n reviewed (49 → 54 activities)

Aligned with SA1–SA6 and the *Repartiment* 2026-27.

- New unit-test reviews: 1.13, 4.10, 5.14, 6.7 (units 2 and 3 have no test). New tests.
- New 5.6 «Altures i circumferència» (altitudes, altitude theorem, central and inscribed angle,
  *arc capaç*, inscribed regular polygon); 5.7–5.13 are the former 5.6–5.12.
- Added contents: percentage on a grid and on the number line (2.3); figure patterns into algebra
  (4.2); convex/concave polygons and quadrilaterals (5.1); building a cubic metre (5.10); quartiles
  and weighted mean (6.3).
- Errors fixed: an exchange rate given as current (2.3); VAT rate of food (2.5); «trial and error
  always works» (4.3); multiplying both sides by 0 (4.8); an invisible error in a median exercise
  (6.3). Index: 84 sessions.

## 2026-10-30 — 1r reviewed (70 → 76 activities)

Aligned with SA1–SA7 and the *Repartiment* 2026-27.

- New unit-test reviews: 2.10, 3.10, 4.11, 5.8, 6.10, 7.11; peer assessment recovered (3.11); unit
  8 has no test. New tests.
- Added contents: proper/improper fractions (3.2); decimal → fraction, lower and upper root (5.4,
  5.5); circle vocabulary, convex/concave angles, intersecting lines, 360° of a quadrilateral
  (unit 6); picturing the square metre (7.3); Fibonacci and the golden ratio (8.2); ages and
  perimeters into algebra (8.3); patterns from a graph (8.5); translation glossary (8.7).
- Errors fixed: slope of the «fastest» stretch (8.5); a rounding rule stated backwards (7.10); a
  powers table row (1.8); population data (3.9). Index: 98 sessions.

## 2026-10-30 — Written tests are no longer published

1r: 7 withdrawn (76 → 70 activities); 2n: 4 (53 → 49); 3r: 6 (54 → 48). 4t never had them. 1r 1.8
became «Repàs de l'examen de la unitat 1».

## 2026-10 — 4t B (Acadèmiques) reviewed (65 → 67 activities)

- New 7.3 «Angles de qualsevol mida» and 10.3 «Fórmules del recompte, Tartaglia i el binomi de
  Newton»: 7.3–7.7 and 10.3–10.8 became 7.4–7.8 and 10.4–10.9.
- Added contents: complementary angles (7), frequency tables, grouped data, class mark (9),
  conditional probability from a table (10), (x−a)² = k and completing the square (4), natural
  logarithm (6). Study dossiers updated. Exercise numbers changed in units 1, 3, 4, 6, 7, 9, 10;
  units 2, 5, 8 keep theirs.

## Earlier — 1r complete and new format in the five courses

- 1r published for the first time (8 units, 76 activities), with printable cards and templates.
- Format (shared `defs.tex`): exercises numbered `unit.activity.exercise` (they all restarted at
  1.1 before); activity titles without the leading «1.»; box headers legible in photocopies; no
  forced page break before exercises (119 pages less); no exercise split across pages.
- `eines/sync.py` and the Codespace definition.
