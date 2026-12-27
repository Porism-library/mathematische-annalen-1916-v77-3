# Notes: ludwig-1916

Bernhard von Ludwig, "Über eindeutige Umkehrbarkeit Abelscher Integrale", printed pp. 362–389,
PDF pp. 52–79. File: `source/entries/ludwig-1916.ptx`.

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), `transcription/conventions.md`, the survey and
  the finished Weyl entry and its review for house style.
- Pass 1: OCR of all 28 pages read; manifest in `manifest.md`.
- Pass 2: page by page, prose from the OCR checked against the page image; every display and every
  dense inline formula read on zooms (300 dpi, 450–600 dpi where glyphs were in doubt). Zooms are in
  `zoom/`. A page comment `<!-- page N (PDF M) -->` marks each printed page.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count checked page by page against the scan (85 displays in all, by my page tally; (23)–(25)
  share one `md`, as they are stacked on PDF 69). 30 arabic-numbered lines, 9 Roman and 4 lettered
  hand tags.
- No macros added to `main.ptx`. No figures. No references to other entries.

## Structure

- Untitled opening (PDF 52) → `introduction`; § 1 to § 6 → `section`s with empty titles, numbered
  1–6 by the build, as printed. The survey mentioned only § 1–§ 5; there is a § 6 (PDF 76).
- Renumbered divisions: none.
- References "§ 1", "§ 5" in the text are `xref`s with custom text to the sections.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 61, the two expansions after "Entwicklungen von der Form": the second factor is printed
  (x − a_ϱ)^ϰ with a **Latin a**, while the first factor (x − α_ϱ)^{−n_ϱ} has α (600 dpi). Comment in
  the source.
- PDF 65, (16): the numerator is printed D(R_1, R_2, ⋯, R_{τ−1}, R_r R_{τ+1}, ⋯ R_{r−1}), with **no
  comma** between R_r and R_{τ+1}.
- PDF 67: "Die Annahme |c_λϱ| **= 0** ist mithin ausgeschlossen, diese Determinante muß also
  verschwinden" — the page prints "=" (no vertical stroke at 600 dpi); the sense calls for ≠.
- PDF 74, Δ: the last range reads σ = 1, 2, ⋯ r − (p + Σ(n_ϱ − **2**)), where (d) on PDF 73 has
  (n_ϱ − 1). Read at 600 dpi; the digit has the same shape as the 2 in "1, 2".
- PDF 76: "Die **p** Werte C_μ/C_{r+p+1} (μ = 1, 2, ⋯ r + p)" — "p" as printed.

## Judgments for the reviewer

1. **Theorem blocks** (reviewers' rule on unheaded statements): the italic list of necessary
   conditions (PDF 59–60) and the italic result on elementary integrals (PDF 76) are `theorem`s; the
   build adds "Theorem 1", "Theorem 2", which the page does not print. In the first, the parenthesis
   "(der Fall b = 1 …)" of item 1 is upright in print but will be italic in the build (comment in the
   source).
   Italic clauses inside running sentences, with upright words between them, are kept as `em` in the
   paragraph rather than made theorems: PDF 58 (elliptic-integral corollary after "d. h.:"), PDF 60
   (§ 3 opening), 61, 62, 67, 71, 78, 79 (the final result "daß der *Ansatz (I) … umkehrbar ist*").
   A reviewer may prefer theorem blocks for the PDF 58 corollary and the PDF 79 result.
2. **(3), PDF 55**: the subscripts of 𝔘 and ℨ are tiny; read as z (the new variable of the (z, s)-surface,
   the analogue of the x in (1)). Elsewhere on the page and later they are clearly x.
3. **(16), PDF 65**: the subscript of R in "R_{τ+1}" is small; read as τ (the shape could also be
   taken for ϰ/x, but only τ makes sense and τ is printed in R_{τ−1} beside it).
4. **(VIII), PDF 77** and the bracket of (30), PDF 78: the relation signs are heavy single bars, the form
   this worn print gives to "=" throughout (also in (I) and (14)); read as "=" (the minus signs inside
   the brackets are visibly thinner). Comment in the source for (VIII).
5. **Normal integrals of the 2nd kind**, PDF 70–75: the Z is an upright sans-serif capital, distinct
   from the italic letters; written `\mathsf{Z}`.
6. **α in (14), PDF 64** and in the text above it: α_μν^{(i)} read as Greek α (wide, round, stroke
   past the bowl, at 600 dpi), as the conventions describe.
7. The matrix on PDF 58 is printed with curly braces and a row of dots; set as `\left\{ matrix
   \right\}` with a row of `\cdots`. The Hauptdeterminante (PDF 62) likewise has a dotted row.
8. Display (c), PDF 73, carries the footnote mark *) inside the display after its condition; PreTeXt
   allows no footnote in mathematics, so the note hangs on "wobei", the word after the display
   (comment in the source).
9. Multi-line displays with a Roman tag ((V), (VI)) carry the `\tag` on the first line, where the label
   is printed; (11), (21), (24), (25) carry their number on the first line likewise.
10. The dissertation title "Über die Nothwendigkeit … erster Gattung" (PDF 56) is printed in quotation
    marks; marked `articletitle` (which sets the quotes). "Abhandlungen der Gesellschaft der
    Wissenschaften zu Göttingen" (PDF 76) is `pubtitle`.
11. "a. a. O. S. n" refers to pages of the author's dissertation, outside the book; kept as text, with
    no XREF comments.

## Faint marks, kept at the sensible reading (no question raised)

- PDF 57: a speck between "a." and "O." in "(a. a. O. S. 36)"; a speck before "Es gelten".
- PDF 63: "(x_ϰ −− a)" in the power sum on the "summen" line shows a doubled/broken minus; read as −.
- PDF 64: in "[D(R_1, R_2, ⋯ R_r)]_{(x,y)=(a,b)}" the b is broken.
- PDF 69: in (22) the lower limit δ_i has a speck like a prime; read δ_i, as in the next display.
  In "(α_σ^{(2)}, β_σ^{(2)}) (σ = 1, 2, ⋯)" the second superscript (2) is broken.
- PDF 71: in the last display the subscript of β in (α_ϱ, β_ϱ) is faint.
- PDF 73: a speck before "+ w" at the start of the second line of the W display.

## Conventions to add

- ≦ / ≧ (Ludwig, PDF 53, 56, 58, 59, 64): printed with the double bar; write `\leq`, `\geq`
  (the plain form, as Weyl's entry does).
- Ludwig's normal integral of the 2nd kind: upright sans-serif Z → `\mathsf{Z}` (PDF 70–75).
- Ludwig's Fraktur polygons (PDF 53 on): 𝔒 Obereck, 𝔘 Untereck, 𝔓 arbitrary polygon, 𝔐, 𝔑, 𝔅, 𝔄,
  ℨ (Verzweigungspolygon; looks like a "3") → `\mathfrak{O U P M N B A Z}`. 𝔅 (B) and 𝔓 (P) are both
  used and differ by shape (𝔓 has the long descender).
- In this print "=" often shows as one heavy bar (worn type); read as "=" when it is thicker than
  the neighbouring minus signs.
