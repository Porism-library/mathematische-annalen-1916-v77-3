# Manifest: weyl-1916

Hermann Weyl, *Über die Gleichverteilung von Zahlen mod. Eins*, Mathematische Annalen 77
(1916), printed pp. 313–352, PDF pp. 3–42. Root element `chapter`, `xml:id="weyl-1916"`.
The entry runs from the title on p. 313 (PDF 3) to "Zürich, den 13. Juli 1914." on p. 352
(PDF 42); the rest of PDF 42 is blank, and Bauer's article begins on PDF 43.

## 1. Front matter

- Title as printed: "Über die Gleichverteilung von Zahlen mod. Eins." (PDF 3), with a footnote
  `*)` on the title (the Göttinger Nachrichten note). The final full stop is dropped.
- Byline: "Von Hermann Weyl in Zürich." → `<author>Hermann Weyl</author>`.
- No abstract, keywords or date at the head; the article is signed "Zürich, den 13. Juli 1914."
  at the end (PDF 42), kept as the last paragraph.

## 2. Divisions

| printed | title | PDF | xml:id |
|---|---|---|---|
| § 1. | Grundlagen. Der lineare Fall | 3 | weyl-1916-sec-1 |
| § 2. | Übertragung auf mehrere Dimensionen. Anwendungen | 8 | weyl-1916-sec-2 |
| § 3. | Die Reihe Σe(φ(n)) für ein Polynom φ | 14 | weyl-1916-sec-3 |
| § 4. | Folgerungen für die Gleichverteilung von Punkten im 𝔑_p | 24 | weyl-1916-sec-4 |
| § 5. | Die Ausnahmefälle | 27 | weyl-1916-sec-5 |
| § 6. | Ausdehnung auf mehrere Parameter | 31 | weyl-1916-sec-6 |
| § 7. | Über die Gleichverteilung willkürlicher Zahlenfolgen | 34 | weyl-1916-sec-7 |
| § 8. | Anhang. Über geschlossene Euklidische Räume | 39 | weyl-1916-sec-8 |

The sections keep their printed numbers 1–8 (`section`, numbered by PreTeXt in the same order).

## 3. Numbered items

Theorems: Satz 1 – Satz 22, `theorem`, `xml:id` `weyl-1916-satz-N`:
Satz 1, 2 (PDF 5); 3, 4, 5 (PDF 9); 6 (PDF 11); 7 (PDF 13–14); 8 (PDF 15); 9 with its "Zusatz"
(PDF 16); 10 (PDF 21); 11 (PDF 24); 12, 13, 14 (PDF 24–25); 15, 16 (PDF 25); 17 (PDF 25–26);
18 (PDF 30–31); 19, 20 (PDF 32); 21 (PDF 38–39); 22 (PDF 39).

Unnumbered statements set as blocks (no heading printed):

| what | PDF | class | xml:id |
|---|---|---|---|
| Hilfssatz (lattice points r₁r₂…r_qξ), italic | 17 | lemma | weyl-1916-hilfssatz-1 |
| Hilfssatz (two variables), italic | 33 | lemma | weyl-1916-hilfssatz-2 |
| "Lemma der Integralrechnung", upright, with "Beweis:" | 35 | lemma + proof | weyl-1916-lemma-integral |

Equations (1)–(22), numbered straight through the article, left-hand labels, each the next in
the run → `number="yes"`, `xml:id` `weyl-1916-eq-N`. (16) and (18) are displays of two lines
with one number (on the first line); (13) and (15) are one number for a braced or two-row
system. One more label: (∗) in the footnote on PDF 22, inside an inline formula.

Footnotes: 24, each `fn` with `xml:id` `weyl-1916-fn-…` (marks *), **), ***) restart on each page).

No figures, no tables.

## 4. Numbering

Journal volume (`porism.numbering="article"`): equations (1)–(22) and Sätze as numbered by the
build. The three unlabelled lemmas share the block counter with the Sätze, so the build's
numbers for Satz 10–22 run ahead of the printed ones (see notes).

## 5. Macros and notation

No macros added. Forms used throughout:
- e(x) = e^{2πix}: `e(x)`; "mod. 1" as text; ≡ `\equiv`; old ≠ `\neq` (conventions).
- ≦, ≧ (double-bar) → `\leq`, `\geq`.
- Fraktur: 𝔞 arc, 𝔰, 𝔇, 𝔑_p (`\mathfrak{R}_p`), 𝔯 lattice point, 𝔩/𝔩_k, 𝔪_h, 𝔵, 𝔜, 𝔈_n,
  𝔄_n, 𝔎 (Flächenstück, Kristall 𝔎_Γ), 𝔭, 𝔮; with bars: \bar{\mathfrak{p}}, \overline{\mathfrak{R}}.
- Sans-serif capitals: 𝖠_i (`\mathsf{A}_i`, PDF 13–14), K (`\mathsf{K}`, PDF 41); Γ, Γ₀ upright
  Greek `\Gamma`; T (translations, PDF 40) `\mathrm{T}`.
- "lim sup." with its full stop: `\operatorname*{lim\,sup.}_{n=\infty}`; limits written n=∞ as printed.
- ϰ (curvature, constant) `\varkappa`; ϑ `\vartheta`; ϱ `\varrho`; ε `\varepsilon`; φ `\varphi`.

## 6. Bibliography

No bibliography; all references are in footnotes, transcribed as printed with `pubtitle` /
`articletitle`. No DOIs added (no network, and none printed).

## 7. Figures and tables

None.

## 8. Render risks

`\operatorname*`, `\substack`, `\overrightarrow`, nested `aligned`/`matrix` inside `md`, `\mathsf`.

## 9. Unreadable

- PDF 23, exponent of (1 − r)^{−3/2}: numerator digit not resolvable (3 or 5); 3 supplied.

## 10. Looks wrong in the original (kept)

See notes, "What looks wrong in the original".

## 11. Judgments

See notes.
