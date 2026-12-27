# Notes: blumenthal-1916

Otto Blumenthal, *Einige Minimums-Sätze über trigonometrische und rationale Polynome*,
printed pp. 390–403, PDF 80–93. The whole entry is in `source/entries/blumenthal-1916.ptx`.

## What was done

- Pass 1: read all fourteen pages, with the OCR text beside them, and wrote `manifest.md`.
- Pass 2: the prose comes from the OCR, checked line by line against zooms. All the mathematics
  was read from zooms (300 dpi; 500–900 dpi for R_4, R_6, the q-definitions, (7), and every
  subscript or exponent that mattered). Page comments mark the start of each printed page.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted page by page against the scan. The counts match (PDF 80: 3, 81: 4, 82: 5,
  83: 3, 84: 9, 85: 7, 86: 3, 87: 6, 88: 9, 89: 4, 90: 4, 91: 8, 92: 6, 93: 6). The exceptions
  are the formulas set on their own lines inside footnotes (PDF 89: two; PDF 90: one). A
  footnote can hold no display in PreTeXt, so those are inline `<m>`, with a comment.
- No figures, no bibliography, no macros added to `main.ptx`.

## Structure and judgments

- **Byline**: "Von Otto Blumenthal in Aachen, zur Zeit im Felde." → `<author>Otto Blumenthal</author>`,
  with the full byline kept in a comment.
- **Introduction**: the paragraph before A. (PDF 80) is the chapter's `introduction`.
- **Unheaded italic statements**, marked up as blocks under the standing rule:
  - "Im Bereiche der Polynome T_n …" (PDF 81) → `fact`;
  - "Von allen Polynomen T_n hat … den kleinsten Wert C_n." (PDF 82, introduced as "den Satz:") → `theorem`;
  - the inequality "Sind p_1, p_2, ⋯, p_m reelle Größen …" (PDF 84) → `lemma`;
  - the "triviales Resultat" "Werden die reellen Koeffizienten … d_0." (PDF 85) → `theorem`;
  - "Wenn … sicher komplexe Wurzeln." (PDF 89, after "Daraus folgt:") → `corollary`;
  - "Ein Minimumpolynom, das zwischen −r und +r … (−r ≦ z ≦ +r)." (PDF 92, after "Also:") → `theorem`.

  These share PreTeXt's counter with Hilfssätze 1–3. Hilfssätze 1–3 come first and keep the
  numbers 1–3; the later blocks get numbers the original does not print.
- **"Bemerkung:"** (spaced, PDF 82) → `remark` with no title.
- **"Beweis durch Schluß von m − 1 auf m."** (PDF 84): "Beweis" is the first word of a
  sentence, not a heading, so the argument is plain paragraphs, not a `proof`.
- **"Ein Sonderfall."** (PDF 89) and **"Im Felde"** (PDF 93) are set spaced. They stay plain
  words, with a comment.
- **Italic phrases inside paragraphs** are `<em>`: PDF 82 "genauen Werte dieses Minimums";
  PDF 85 "so entsteht … Satz anwenden" and "Diese Bedingung (12) muß …"; PDF 87 "unsere
  notwendige Bedingung …"; PDF 89 "unser Kriterium stellt sich …" and "praktische"; PDF 90
  "Minimum des Ausdruckes" / "für ein trigonometrisches Polynom, das überhaupt reelle
  Nullstellen haben soll." In that last phrase "überhaupt" is also spaced; this is not marked
  (comment). In the PDF 85 italic sentence the section letter "A." is printed upright, so the
  `em` is split around the `xref`.
- **Cases "1)" and "2)"** (PDF 86, 87) lie far apart in the running text. They are kept as
  words at the start of their paragraphs, not as a list.
- **"n = 1", "n = 2", "n = 3"** (PDF 88), the centred headings over R_2, R_4, R_6, are
  one-line displays.
- **Page reference** "(siehe Fußnote S. 391)" (PDF 90) is an `xref` to the footnote on p. 391
  (`blumenthal-1916-fn-2`), with link text "S. 391".
- **"nach einem oben (Abschnitt A.) bewiesenen Hilfssatz"** (PDF 91) means the unheaded
  inequality lemma, but the text names only the section, so the `xref` goes to section A.
- **Equation labels**: (1)–(16) are `number="yes"`. (3'), (5'), (10'), (13'), (14'), (15'),
  (16') and the lettered (A_T), (A_P) are `\tag{...}`. The tag for (A_T) is set as
  `$A_{\mathrm{T}}$`, with an italic A and upright subscripts T and P, as printed.
- **Ordinal superscripts in text** ("(2n)^{ten}", "(n−1)^{ten}", "n^{ten}", "(2n)^{ter}") are
  written `<m>(2n)^{\text{ten}}</m>`.

## Renumbered divisions

| printed | PreTeXt number | xml:id |
|---|---|---|
| A. (Trigonometrische Polynome mit lauter reellen Nullstellen) | Section 1 | blumenthal-1916-sec-a |
| B. (Anwendung auf rationale Polynome) | Section 2 | blumenthal-1916-sec-b |
| C. (Erweiterungen) | Section 3 | blumenthal-1916-sec-c |

Every reference to them in the entry ("Abschnitt A.", "in A.", "des Abschnittes B.") is an
`xref text="custom"` that shows the letter. No other entry refers to them.

## Kept as printed (checked on zooms; they look wrong but the page prints them so)

- PDF 81: "Sind ξ_1, ⋯, ξ_n die verlangten Nullstellen" and the displayed list "ξ_1, ξ_2, ⋯, ξ_n".
  Both end in subscript n, although there are 2n zeros (the product in (4) runs to 2n).
- PDF 81: "Dieser Faktor ist aber = 1, wegen (2)". The sign is left free just before, but the
  page prints "= 1".
- PDF 82: "den kleinsten Wert C_n." The quantity minimised just before is C_n^2. There is a
  dot after C_n at mid-height but no visible exponent; read as C_n and a full stop.
- PDF 83, (7): the factors are printed 1/2^n (line 2) and 1/2^{n−1} (line 5). The product of
  2n factors would give 2^{2n} and 2^{2n−1}, and the text below drops the factor 1/2^{2(n−1)}.
  Each exponent is a single "n" at 600 dpi.
- PDF 88: "Ausdrck" (for "Ausdruck"), confirmed at 600 dpi.
- PDF 88, R_4 line 2: "(36 d_0 d_4 − d_2^2}". The bracket is closed by the brace alone, with no
  ")", unlike line 3, which has ")}".
- PDF 88, R_6 line 2: "{82 q_4' + 40 q_4''} α ᾱ^2 (α²γ̄² + ᾱ²γ²)". Homogeneity calls for α²ᾱ².
  The first α has no exponent at 900 dpi. **Reviewer:** the exponent of ᾱ is a small blob read
  as 2, like the other exponents in the line. It could be 3 (PDF 88, R_6 line 2).
- PDF 88, R_6 line 7: "+ {1052 q_5' − 364 q_5''} αᾱγ²γ̄²(αγ̄ + ᾱγ)". By the symmetry of the
  formula this should be q_7; the page prints the subscript 5 twice.
- PDF 93: the quotient m_1(z)/(z − r) is printed with "m_1(z) =" as its left side.
- PDF 89: "x^4 + 1 = 0 und x^4 − 1 = 0" use x, not z, as printed.

## Faint marks (sensible reading, no question)

- PDF 92, (15'): a speck after the exponent of z^{n−1} in the first fraction. Ignored.
- PDF 81, (4): the first ξ_k in the exponent is worn (it looks like ζ). Read as ξ_k, like its
  partner in the same display.

## Glyphs settled

- α (Greek) in the substitution (11) and everything after it: wide, round, and open at the
  right. Compared with the Latin italic a in "(z + a)^{2n}" and "d_k = binom(2n,k) a^k"
  (PDF 87), which is narrow with a hooked top.
- γ (Greek, with a descender loop) throughout B. The OCR reads it as "y".
- δ_k (Greek) in Q(z) on PDF 91, distinct from the d_k of P(z).
- Γ_n and Π_{2n} are upright capital Greek letters (`\Gamma`, `\Pi`).

## Conventions to add

- ≦ and ≧ (the printed forms with a double bar) are written `\leq` and `\geq`.
- The upright capital Greek letters Γ and Π are written `\Gamma` and `\Pi`.
- A formula set on its own line inside a footnote is an inline `<m>` with a comment, since
  a PreTeXt `fn` holds no display.
- An ordinal superscript in the prose ("(2n)^{ten}") is `<m>(2n)^{\text{ten}}</m>`.

## Not settled / for the reviewer

- R_6 line 2, the exponent of ᾱ (2 or 3), PDF 88 (see above).
