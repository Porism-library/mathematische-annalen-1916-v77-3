# Notes: weyl-1916

Hermann Weyl, *Über die Gleichverteilung von Zahlen mod. Eins*, printed pp. 313–352 (PDF 3–42).

## What was done

- Read the skill (SKILL.md, scans, pitfalls, identifiers, numbering, block classes, macros) and
  `transcription/conventions.md`.
- Every page was read on two 286–300 dpi zooms of the text block (top and bottom half), with the
  OCR text beside it; dense or doubtful places were zoomed again at 500–1200 dpi.
- Prose comes from the OCR, corrected word by word against the zooms; all mathematics was
  typed from the zooms.
- Wrote the whole entry in `source/entries/weyl-1916.ptx`: 8 sections, 22 `theorem`s (Satz 1–22),
  3 `lemma`s (one with a `proof`), equations (1)–(22), 24 footnotes, and a page comment at the
  start of each printed page 313–352.
- No figures. No macros added to `main.ptx`.
- `./scan validate`: **clean**, every reference has its target.
- Display count was checked page by page while writing (each display the page sets off on its
  own line is an `md`; a display of several lines is one `md` with several `mrow`s).
  Exception: the two displays inside the footnote on PDF 22 (see Judgments).

## Renumbered divisions

None. § 1–§ 8 are `section`s numbered 1–8 by PreTeXt, as printed. References "§ 2", "§ 3",
"§ 5", "Anhang" are `xref`s with the printed text.

## Numbering: the three unlabelled lemmas (decision for a reviewer)

Following the standing rule, the two italic Hilfssätze (PDF 17, PDF 33) and the
"Lemma der Integralrechnung" (PDF 35, upright, with "Beweis:") are `lemma`s, although the page
prints no heading. They share the block counter with the Sätze, so **the build numbers Satz 10–22
one to three ahead of the page**:
- Hilfssatz 1 (PDF 17) comes after Satz 9: printed Satz 10–20 build as 11–21;
- Hilfssatz 2 (PDF 33) and the Lemma (PDF 35) come after Satz 20: printed Satz 21 and 22 build
  as 24 and 25.
Every reference in the text is an `xref` with `text="custom"` and the printed words ("Satz 9",
"Satzes 15"), so the prose is unaffected; only the block headings differ. The porism XSL has no
way to leave a block unnumbered. A reviewer may prefer another markup for these three
statements; the `Original:` comments mark each.

## Conventions to add

- ≦ and ≧ (the double-bar forms Weyl prints throughout) → `\leq`, `\geq` (plain, standard form).
- "lim sup." printed with its full stop and limits below → `\operatorname*{lim\,sup.}_{n=\infty}`.
- Limits printed "n = ∞" under lim are kept: `\lim_{n=\infty}`.
- Weyl's sans-serif capitals: 𝖠_i (Bohl's angles, PDF 13–14) `\mathsf{A}`, the ball K (PDF 41)
  `\mathsf{K}`; the sans Γ is ordinary upright `\Gamma`, the translation group T (PDF 40) `\mathrm{T}`.
- Weyl's Fraktur letters beyond 𝔞: 𝔰, 𝔇, 𝔑 (`\mathfrak{R}`), 𝔯, 𝔩, 𝔪, 𝔵, 𝔜, 𝔈, 𝔄, 𝔎, 𝔭, 𝔮.
  𝔑 (R) and 𝔎 (K) are told apart on PDF 40, where "im 𝔑_p … auch in 𝔎_Γ" stand side by side.
- ϰ for Weyl's Gaussian curvature (PDF 12) and constant (PDF 20, 21, 33): `\varkappa`
  (smaller and upright, unlike the curled x in "xy" on the same line, PDF 12).
- ϱ (PDF 20, 33) `\varrho`; ϑ for the theta function `\vartheta`.
- Old ≠: occurrences in this entry, all read as `\neq` because + would be meaningless
  (the convention is still flagged unsettled): PDF 5 (m ≠ 0, twice, text and Satz 1),
  PDF 6 (m ≠ 0), PDF 17 (ξ (m ≠ 0)), PDF 30 (t_h ≠ 0), PDF 36 (m ≠ 0).
- "Nº." in the Enseignement footnote written with U+00BA (validation warns about U+00B0).

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 5, Satz 1: "ganse Zahl" for "ganze" (the letter is an s without the descender of the
  italic z in "ganzzahligen", 600 dpi).
- PDF 10: the fraction e(a + γt) − e(α) over γ: the first letter has the narrow, hooked shape of
  Latin a, the second is α (1000 dpi). Kept as a; a reviewer should look (PDF 10, display after
  "auf der linken Seite sich zu").
- PDF 30: "nur für jene C Wertsysteme (y)" — an italic C where the period has G members.
- PDF 35, equation (22): no integral sign is printed between Σ and |f_ν(x)|² dx. A reader has
  pencilled one in, with limits 1 and 0; that pencil mark is not transcribed.
- PDF 40: "(1, 0 ⋯, 0)" lacks the comma after 0.
- PDF 39 (§ 8): "verstanden wir" (past tense) as printed.
- PDF 24: ϑ(z; v) after ϑ(v; z) on PDF 23 — argument order as printed.
- PDF 18 ff.: φ(r, k), φ(r, s, l) — Weyl reuses φ for the auxiliary polynomials (600 dpi).

## Uncertain readings for a reviewer

- PDF 23: exponent of (1 − r)^{−3/2}: the small numerator cannot be told between 3 and 5 even at
  1200 dpi; 3 is supplied (the series requires it), with an `UNREADABLE` comment.
- PDF 20: exponents of n₁, n₂ in N read as 2^{q−3}, 2^{q−4} (printed small, the q−3 raised over
  the 2); this agrees with the exponent sum 1·2^{q−3} + 2·2^{q−4} + … printed below.
- PDF 5: the subscript of f_ε ("Reihe f_ε finden … f₁ = f_ε − ε") is a tiny ε-like glyph; read as ε.
- PDF 27, footnote ***): year of *Die Idee der Riemannschen Fläche* read "1913"; the last digit
  is worn and at 800 dpi looks much like the 8 of "78" in the same line.
- PDF 39, footnote *): "Act. Math. 37, S. 188ff." — the last digit could be 3 or 8; it matches
  the 8 before it. Same type: PDF 39 footnote ***) "S. 333", "S. 663" read with 3s.
- PDF 35, footnote: "Math. Ann. 67 (1909), S. 243f." — read on the 286 dpi zoom; worn at 900 dpi.
- PDF 29 ff.: the manifolds 𝔈_n read as Fraktur E (a tongue to the right in the middle), not ℭ.
- PDF 31, 39 ff.: the Flächenstück and the Kristall read as Fraktur 𝔎 (K).

## Faint marks (kept at their sensible reading)

- PDF 6, footnote **): "Cambridge" — the m is broken and prints as "Ca.nbridge".
- PDF 36: a speck after "daß" before the display l₁ ≤ l₂ ≤ … looks like a full stop; not kept.
- PDF 39, footnote ***): the ß of "Preuß." is raised and broken.
- PDF 25: a dot after "asymptotisch" in Satz 15; PDF 18 a mark between "Beim" and "Beweise"; noise.

## Judgments

- The footnote on the title is hung on the first words of § 1 ("Es seien"), since a `title`
  holds no `fn` (comment in the source).
- Satz 9's "{Zusatz: …}" is kept inside the theorem's statement as a second paragraph, braces and
  all, so as not to add a block.
- The footnote on PDF 22–23 holds two displays, ζ(1 + ti) = o(lg t) and the labelled (∗); a
  footnote holds no `md`, so both are inline `\displaystyle` formulas, the label written "(∗)" in
  the formula. The footnote's continuation on PDF 23 is marked with a page comment inside it.
- Upright words inside italic statements (Satz 4's parenthesis, Satz 10's closing clause, "mod. 1"
  everywhere) are not marked; PreTeXt sets the whole statement italic.
- Italic run-in statements in the prose that are not Sätze (PDF 12 torus loxodrome, Bohl's form of
  Satz 5; PDF 13 Bohl's angles) are `em`, as printed.
- "1. Schritt.", "2. Schritt.", "Der 3. Schritt" (spaced in print) stay words of the paragraph.
- The closing "Zürich, den 13. Juli 1914." is the last paragraph of § 8.
- Book and journal titles in footnotes are `pubtitle`, article titles `articletitle`;
  page ranges with the printed dash are `ndash`.
- In Satz 14 the display (x₁ ≡ φ₁(n), …) that begins PDF 25 is inside the statement (it belongs
  to the sentence); the page comment for p. 335 sits just before it.

## References to other entries

None.
