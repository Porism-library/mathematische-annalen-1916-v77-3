# Notes: bauer-1916, "Zur Theorie der algebraischen Zahlkörper" (pp. 353–356, PDF 43–46)

## What was done
- Pass 1: read the four pages and the OCR; manifest in `manifest.md`.
- Pass 2: transcribed the whole article into `source/entries/bauer-1916.ptx`. The prose comes from the OCR, checked against 300-dpi zooms of every paragraph. The mathematics comes from the zooms (600 dpi for display (2), the fraction f/d_i and the word "Anzahl").
- Pass 3: `./scan validate` is clean, and every reference has a target.
- Displays: 3 (PDF 43) + 4 (PDF 44) + 5 (PDF 45) + 2 (PDF 46) = 14. The file has 14 `md` displays.
- Footnotes: 4. Page comments are in place for pp. 353–356.

## Structure and markup choices
- The articles "1." to "4." are `section`s with an empty `<title/>`. The article numbering prints them 1–4, as the page does.
- Satz I (PDF 43) and Satz I* (PDF 44) are `theorem`s titled "I" and "I*". In the original, I's statement is set upright and I*'s in italic. PreTeXt sets both alike.
- Two unnumbered, untitled Sätze on PDF 46 (the n-th roots of unity theorem, and the theorem about the composite field) are set upright. Following the standing rule, they are `theorem`s, so PreTeXt adds a heading the original lacks.
- "Satz I." / "I*." in the text are `xref text="custom"` to the theorems.
- "nach dem Punkte 2)" (PDF 45) means item 2) in the paragraph of section 2 that says which primes make up A and B. It is an `xref` to that paragraph (`bauer-1916-p-mengen`) with the text "2)". A reviewer should check this reading: it could also mean section 2. The paragraph lies inside section 2 either way.
- Footnote citations: journal names are `pubtitle`; the titles of cited papers are `articletitle`.
- The prose references to "früheren Noten" and "die zitierten Noten" point to papers outside the book. They have no XREF comment, because they are footnoted citations rather than labels.

## Readings a reviewer should check
- PDF 44, Satz I*: OCR read "Ansahl". The italic letter is shaped much like an s, but it is wider than the s of "Ausnahmen" on the same line. Transcribed as "Anzahl", and the source has a comment.
- PDF 44, display (2): `p = \Pi y_i`. The letter is an italic Latin y, not a Fraktur letter (600-dpi zoom). The same y_i appears on PDF 45, line 1.
- PDF 45, `f_i = f/d_i`: the numerator is a small italic f. It is the f of "f^ten Grades".
- PDF 44: "deren „Dichtigkeit“ nach Frobenius ≠ 0": the old not-equal sign, written `\neq` per conventions.
- PDF 46: the I of "Im" and the n of "nur" in the last Satz are broken in the print. They are read as "Im" and "nur", with a comment.
- PDF 46, display: `(c_i rat. ganz)` printed centred under f(x) = …: a second `mrow` of the same display.

## Looks wrong in the original (kept as printed)
- PDF 44: "der Unterkörper eines Galoissche Bereiches" (for "Galoisschen").
- PDF 46, footnote: "aus der allgemeinen Dedekindschen Reihe" (presumably "Regel").

## Renumbered divisions
None. The sections keep their printed numbers 1–4.

## Conventions to add
- An untitled article "1.", "2.", … in a short note is a `section` with `<title/>`.
- Superscript ordinal endings ("f^ten", "f^ter", "n^ten") are written `f^{\text{ten}}` in math.

Not done here (left to the worker and reviewer): the HTML and PDF builds.
