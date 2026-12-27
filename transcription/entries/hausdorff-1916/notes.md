# Notes: hausdorff-1916

F. Hausdorff, *Die Mächtigkeit der Borelschen Mengen*, printed pp. 430–437 (PDF 120–127).

## What was done

- Pass 1: read the OCR of PDF 120–127 and each page image; manifest in `manifest.md`.
- Pass 2: transcribed the whole article into `source/entries/hausdorff-1916.ptx`, prose from
  the OCR checked line by line against 300–600 dpi zooms, all mathematics from the zooms.
  Page comments for pp. 430–437. Six footnotes, one theorem, 26 displays (2, 1, 1, 5, 6, 7,
  4, 0 on PDF 120–127; counted against the file). No macros added, no figures.
- Pass 3: `./scan validate` is clean, every reference has its target.

## Structure

- No sections. The class lists (1), (2), (3), (4), (ω), (ω+1) (PDF 120–121) and [1]–[4]
  (PDF 121) are indented paragraphs beginning with the class label; kept as paragraphs with
  the label as text (numeric labels as text, Greek ones as `<m>`). They are not linked:
  later mentions such as "Klasse (1)", "Klassen (5) und [4]" are class names, not references.
- The bold main theorem (PDF 123) has no heading in print; marked up as `theorem` (standing
  rule), so PreTeXt adds a heading and number. The argument after it has no "Beweis" heading
  and is plain paragraphs.
- The label (G) is printed three times (PDF 124, 125, 126) on different displays; each has
  `\tag{G}`; in the two-line displays the tag is on the second row, where the page prints it.
  "die beigesetzte Bezeichnung (G)" (PDF 124) is an `xref text="custom"` to the first one
  (`hausdorff-1916-eq-G`).
- Byline "Von F. Hausdorff in Greifswald." kept in a comment; `<author>F. Hausdorff</author>`.

## Readings a reviewer should check

- PDF 122, "Die *Differenz* zweier Mengen" and PDF 126, "mit genügend großen *letzten* oberen
  Indizes": in both italic words the letter where z belongs looks like an s at 600 dpi (OCR:
  "Differens", "letsten"). As the same italic glyph does it both times, and these are the
  only italic lower-case z's in the article, I read it as this font's italic z and wrote
  "Differenz", "letzten", with a comment at each. If the reviewer takes the glyph as s, both
  are misprints to keep as printed.
- PDF 126, (G) display: the subscript of p in A₃^{p₃} is a tiny blurred digit; read p₃, as in
  "Werte p₃" four lines above.
- PDF 122, footnote: "(2) 12 (1912)" has worn digits; read at their sensible value (comment).
- PDF 123, footnote: "Acta Math. 30 (1906)": the first digit could be 3 or 8 at 300 dpi; 30.

## Conventions to add

- **≦ / ≧ (Hausdorff)**: Hausdorff prints inclusion of sets as ≦ and ≧ (M₁ ≦ M₂ ≦ …, PDF 122;
  A ≦ A₁, V₁ + V₂ ≦ A₁^{p₁}, PDF 124–126; D ≦ G, A ≧ D ≧ Δ, PDF 127), the same sign as ≦ for
  numbers (1 ≦ α < Ω, PDF 121; Entfernung ≦ ϱ, PDF 124). Written `\leq`, `\geq` throughout
  (plain standard form of ≦), not `\subseteq`.
- **ϱ**: the radius ϱ (PDF 124 footnote) is written `\rho`.
- **Small summation sign**: in Δ = 𝔇(∑V_α, ∑V_{αβ}, …) (PDF 126) the ∑ is text-sized in the
  display; written `{\textstyle\sum}`.
- **ℵ**: Hausdorff's ℵ for the power of the continuum (PDF 127) is `\aleph`.

## Other small decisions

- Line-end hyphens removed where the word is one word ("Gebieten", "Verdichtungspunkte",
  "Kugelgebiet", "letztgenannte", "Konstruktion", …); the suspended hyphens "Summen- und",
  "(Summen-)", "(Durchschnitts-)Indizes" are kept.
- "rechtsstehende" (PDF 125, line 2) and "rechts stehende" (PDF 125, after (G)) are both kept
  as printed.
- "(G. d. M. S. 318)" in the footnote on PDF 126 has no comma after "M.", unlike the other
  citations of G. d. M.; kept as printed.
- "x kann also nicht zu D gehören" (PDF 127) begins a sentence with the small x; kept.
- Italic words are `<em>`, including "Limes (Limes von Limites)" (PDF 122) where only
  "Limes", "Limes", "Limites" are italic, "von" upright.
- Book and journal titles in footnotes are `<pubtitle>`; article titles (Carathéodory,
  Lebesgue, Young, Baire) are `<articletitle>`.
- No running heads, page numbers or the closing rule on PDF 127 are transcribed.

## Renumbered divisions

None.

## Looks wrong in the original

Nothing confirmed (see the z/s question above).
