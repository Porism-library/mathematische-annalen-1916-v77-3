# Notes: sz-nagy-1916

Julius v. Sz. Nagy, "Über die reellen Züge algebraischer ebener und Raum-Kurven",
printed pp. 416-429, PDF 106-119. File: `source/entries/sz-nagy-1916.ptx`.

## What was done

- Pass 1: read all 14 page images with the OCR text; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked line by line against the page images and zooms; every
  formula read from zooms (300-600 dpi). Zooms are in `zoom/`.
- Pass 3: `./scan validate`: clean, every reference has its target.
- Displays counted page by page and checked against the scan: PDF 107: 2, 109: 2, 110: 1,
  111: 3, 112: 3, 113: 1, 114: 4, 115: 9, 116: 4, 117: 2, 118: 9, 119: 1 (41 in all).
- No figures, no macros added, no bibliography list (citations are in footnotes, all outside
  the book).

## Structure

- Untitled opening text (PDF 106-107) is the chapter's `introduction`; §§ 1-3 are sections
  with `<title/>` (the print gives no titles), ids `sz-nagy-1916-sec-1` to `-sec-3`.
- The title's footnote `*)` hangs on the first words "Wir nennen" (PreTeXt allows no footnote in
  a title).
- Equations (1)-(8) are the article's own run: `number="yes"`, ids `sz-nagy-1916-eq-1` to `-eq-8`.
  (6) is two lines with one number: one `mrow` with `gathered`.
- Ten statements set in italics with no heading are `theorem` blocks (standing rule), so the
  build prints "Theorem" and a number the original does not have. They are listed in the
  manifest. Where the italic statement runs on in the same paragraph after "Allgemeiner:"
  (PDF 109) and "... aussprechen:" (PDF 113), the paragraph was split before the theorem; the
  statement keeps its printed lowercase first word ("wenn", "für").
- Upright parenthetical text inside italic statements (PDF 107 "(entweder, weil ... existiert)";
  PDF 113 "(mit einem (m-2)-fachen Punkte)" and "(Statt eines ... auftreten.)") is kept inside
  the statement, so PreTeXt sets it in italics; noted in comments.

## Notation

- The author distinguishes `C_m^{(m-2)}` from barred `\overline{C}_m^{(m-2)}` (the curves whose
  only singularity is the (m-2)-fold point with distinct tangents, introduced on PDF 108). The
  OCR shows the barred form as "Ü". The bar was read occurrence by occurrence; barred on PDF 108
  (once), 109 (4), 110 (7), 111 (first line), 112 ("gemacht", "ohne Doppelpunkte"); all others
  unbarred. Reviewer: worth a glance at PDF 109-112.
- ≧ and ≦ written `\geq`, `\leq` (plain form). Ordinal superscripts `m^{\text{ter}}`,
  `(m-2)^{\text{ten}}`, `k^{\text{ten}}`. Baseline dots "2, 3, ..." on PDF 111 as `\ldots`; centred
  dots as `\cdots`.

## Looks wrong in the original (kept as printed)

- PDF 109: "Kurve C_m^{(m-1)}" where the article everywhere else has (m-2). Zoomed at 600 dpi;
  the digit has the shape of a 1, and the OCR reads 1 too. Kept, with a comment.
- PDF 110: "Zng" for "Zug" (turned letter, confirmed at 600 dpi). Kept.
- PDF 110: no full stop after "also der Zug ist unpaar" and after "in anderem Falle aber nicht"
  (both paragraph ends; confirmed at 600 dpi). Kept.
- PDF 113: "Dies Transformation" (for "Diese"); "mit p+1 paaren Züge"; "der zwei unpaare Züge
  enthalten kann" (Zweige meant). Kept.
- PDF 117: "in den Punkt 0": printed as an upright figure 0, not the italic O used for this
  point everywhere else. Kept as the figure 0 in text, with a comment.
- PDF 118: in the chain of inequalities "... + 2e_p + f_2 + 2e_{p+1}": f_2 where f_p is
  expected (confirmed at 600 dpi). Kept.
- PDF 119: "Es gibt für jede Ordnung solche algebraische Raumkurven": no n after "Ordnung". Kept.
- PDF 107: "die aus einem Zuge vom Index n - 4 gebildet wird" ("wird" with plural subject). Kept.
- PDF 108: "um O den Winkel π schreiben" (beschreiben meant). Kept.

## Faint or broken marks (sensible reading kept, with a comment)

- PDF 107: "kleine", with a broken l (OCR "kieine").
- PDF 109: "Verzweigungsgeraden" (before "dar."), where the u after "g" is worn and looks like n.
  It could be a turned letter ("Verzweignngsgeraden"); at 600 dpi it is not clear. Read as
  printed correctly.
- PDF 114: "Zweige" at a line end, the final e broken.
- PDF 117: a stray dot after the label "(8)" is left out.

## Judgments for the reviewer

- PDF 118, display after "Aus der Gleichung": read `(i_2 + i_3 + \cdots + i_{p+1})`. At 600 dpi
  the two subscripts look much alike; read as 2 and 3, as in the same formula on PDF 115, where
  they are clear.
- PDF 118: the continuation line "+ f_{p+1} + 1" of the chain is set to the right in the print;
  here it is an aligned row indented with `\qquad`.
- The footnote `***)` "A. a. O." (PDF 106) refers back to footnote `**)`; it is left as text,
  not linked.
- The quoted paper titles in the footnotes are `<q><articletitle>`, the journals `<pubtitle>`,
  as in other entries of the book.
- "Speziell gibt es ..." (PDF 117) was marked up as a `theorem`, not a `corollary`, to match the
  other unheaded statements.

## Renumbered divisions

None (§ 1-§ 3 are PreTeXt sections 1-3).

## Conventions to add

- Barred and unbarred `C_m^{(m-2)}` (this article only): `\overline{C}_m^{(m-2)}` for the barred
  form, read occurrence by occurrence.
- ≧ / ≦ written `\geq` / `\leq` (Weyl's entry already does this).

## Unreadable

Nothing.
