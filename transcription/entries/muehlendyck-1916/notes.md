# Notes: muehlendyck-1916

Otto Mühlendyck, "Über die regulären eindimensionalen analytischen Somenmannigfaltigkeiten",
printed pp. 404–415, PDF 94–105. Transcribed into `source/entries/muehlendyck-1916.ptx`.

## What was done

- Pass 1: I looked at every page image beside the OCR (`./scan pagetext 94 105`) and wrote
  `manifest.md`. Zoom boxes came from `./scan lines` (points × 150/72), because the page images
  as displayed are scaled.
- Pass 2: Prose comes from the OCR, corrected against the image. Every display and every
  inline formula with a Fraktur letter, a bar, a prime or a relation sign was read on zooms
  (300–1200 dpi; the zooms are in `zoom/`). Page comments `<!-- page N (PDF M) -->` mark
  every printed page.
- Pass 3: `./scan validate` is clean, and every reference has its target. I did not build HTML
  or PDF.
- Counts: 43 displays, the same number as on the pages (94:1, 95:7, 96:6, 97:9, 98:4, 99:5,
  100:3, 101:4, 102:1, 103:1, 104:1, 105:1). There are 24 numbered equations (1)–(24) with
  `number="yes"` and five hand labels: the repeated (18), (19), (20) on PDF 100–101, and (a),
  (b) in Satz 4. Four theorems (Satz 1–4) and five footnotes.
- No macros added. No figures.

## Renumbered divisions

None. The sections 1., 2., 3. keep their numbers. "Einleitung" is unnumbered and
becomes the chapter's `introduction`.

## Judgments for the reviewer

1. **"Einleitung" heading (PDF 94).** PreTeXt allows no `title` in an `introduction`, and has no
   unnumbered section. Making "Einleitung" a section would renumber 1–3 as 2–4. So the heading
   is kept as a paragraph of its own, `<p><alert>Einleitung.</alert></p>`, at the head of the
   introduction, with a comment. A book-wide rule for this would help (see Conventions to add).
2. **≠ against ≢.** The page prints two different signs, and I transcribed each one as it shows:
   - The plus-like old ≠ (conventions) in the display of PDF 94 (`(αα) … ≠ 0`) and in (1), (5)
     and (8) → `\neq`.
   - A three-bar sign with a stroke through it, clearly ≢ at 600 dpi, in the text of PDF 94
     (`(αα) ≢ 0`), in (13) and (15) (PDF 98), and in Satz 3 and Satz 4 (`𝔖 1/ℜ² ≢ 0`, PDF 100,
     104) → `\not\equiv`.

   The sense is the same ("not (identically) zero"), but the glyphs differ, so they are kept
   apart.
3. **(14), first line (PDF 98).** The sign after dη/dϑ prints as one thick bar, even at 1200
   dpi. I read it as "=" (S = dη/dϑ = ½ 𝔙(𝔭𝔭)/𝔖(𝔭𝔭)). (7) confirms this: from
   dϑ + dη·ε = −2√(𝔭𝔭) dt it follows that dη/dϑ = +½ 𝔙(𝔭𝔭)/𝔖(𝔭𝔭). Reading the bar as a minus
   would give a different formula.
4. **(9) (PDF 97).** The radicals in the three denominators reach the fraction bar and have no
   bar of their own. They are taken to cover the whole of (𝔭𝔭)(𝔭′𝔭′) − (𝔭𝔭′)², as the radical
   in (10) does (it has its bar).
5. **𝔙 (PDF 95 and later).** The vector-part operator is read as Fraktur V (𝔙, "vektorisch").
   It could be taken for 𝔅; the pairing with 𝔖 ("skalar") settles it.
6. **ℨ, 𝔜, 𝔛, ℜ, 𝔗, 𝔄, 𝔉, 𝔠, 𝔲, 𝔳, 𝔵** are all Fraktur, read on zooms. 𝔠 (the soma, PDF 100 on)
   is kept apart from the Latin italic C_1, C_2, C_3 (the trihedral).
7. **Footnote mark inside a display (PDF 96).** The *) is printed after "dt" in the second line
   of (3). The footnote follows the display, with a comment.
8. **Footnote **) printed twice (PDF 95).** The mark stands after "Biquaternionen." and again after
   "Studys". The footnote is attached at the first mark, and the second is recorded in a comment.
   Its text, Study's "Grundlagen und Ziele …", fits both places.
9. **Page references "S. 405" (PDF 96 and 103 footnotes).** Both are `xref`s to footnote **) of
   PDF 95 (`muehlendyck-1916-fn-study-grundlagen-2`), the "zweites Zitat" on p. 405.
10. **Repeated (18), (19), (20) (PDF 100–101).** These are printed again with their numbers, so they
    get `\tag{18}`, `\tag{19}`, `\tag{20}` and their own ids (`…-eq-18-again`, and so on).
    References in the text go to the first occurrence.
11. **Labels (a), (b) (PDF 104–105).** Bold upright Latin a and b, not the Fraktur 𝔞 (checked at
    900 dpi) → `\tag{a}`, `\tag{b}`.
12. **(3) (PDF 96).** I aligned the three lines at "=" and put the number on the middle line, where
    the label is printed. (9) and (12) carry the number on their first line, as printed.

## Looks wrong in the original (kept as printed)

- PDF 100, the repeated (18), third line: dℨ/dϑ = −𝔜/ℜ. On PDF 99, (18) has −𝔜/𝔗. Read at
  500 dpi. There is a comment in the source.
- PDF 102: "zufolge (13) 𝔭 ≡ 𝔭̄". The digit is clearly 3 at 900 dpi; (19) seems meant. Kept,
  and the `xref` points to (13).
- PDF 102: "in der ersten SomenM_1", printed without the hyphen used everywhere else. Kept,
  with a comment.
- PDF 103: "ein mit dem Protosoma zusammenfallender Soma" (twice). The grammar is the
  author's. Kept, with no comment.

## Faint marks (settled, no question)

- PDF 94: in the second display, the first α_0 looks like a Latin a in the worn print. Read as α_0.
- PDF 97, (11): the minus in the denominator is printed broken ("− −"). Read as one minus.
- PDF 103: the bar over the middle ϑ̄ in "1/ℜ²(ϑ̄)" is faint but visible at 1200 dpi.
- PDF 104: "bezogenen" in Satz 4 has a worn letter.
- OCR errors that are not the printer's, transcribed as the page shows: "multipliziert"
  (OCR "multiplieiert"), "zuläßt" ("zulüßt"), "Biquaternionen" ("Biqualternionen"),
  "Existenzbereich", "besitzen", "zweitens", "zu", "bezogenen" (OCR s for italic z),
  "nicht" ("nieht"), "Richtungskosinus" ("Richtungskosinas").

## Conventions to add

- **≢ (struck three-bar sign)**: distinct from the old plus-like ≠. Mühlendyck uses both
  (≢ in the text of PDF 94, in (13), (15), Satz 3, Satz 4; ≠ in (1), (5), (8), PDF 94 display).
  Write: `\not\equiv`.
- **Fraktur in Mühlendyck**: 𝔞, 𝔞_i (biquaternion and dual coordinates), 𝔵, 𝔖 / 𝔙 (scalar
  and vector part), 𝔭, 𝔛, 𝔜, ℨ, ℜ, 𝔗, 𝔄, 𝔉, 𝔠, 𝔲, 𝔳 → `\mathfrak{…}`. ϑ → `\vartheta`, ε
  (dual unit) → `\varepsilon`.
- **An unnumbered introductory heading** ("Einleitung") before numbered sections: kept as
  `<p><alert>Einleitung.</alert></p>` at the head of the chapter's `introduction`. This needs
  a book-wide decision.
- **A display printed again with its number**: `\tag{N}` with an id ending `-again`.
  References go to the first occurrence.
