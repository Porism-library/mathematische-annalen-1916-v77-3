# Notes: knopp-1916

Konrad Knopp, "Bemerkungen zur Struktur einer linearen perfekten nirgends dichten Punktmenge",
printed pp. 438–451, PDF 128–141. File: `source/entries/knopp-1916.ptx`.

## What was done

- Pass 1: read all 14 pages as images beside the OCR (`./scan pagetext 128 141`); manifest in
  `manifest.md`.
- Pass 2: prose from the OCR, checked against 300-dpi zooms paragraph by paragraph; all
  mathematics read from zooms (600 dpi where a sign or subscript was in doubt). Zooms are in `zoom/`.
- Figures: Fig. 1 (PDF 131) and Fig. 2 (PDF 134) cropped from the scan, not redrawn
  (`assets/knopp-1916-figure-1`, `-2`). Each has an empty caption (PreTeXt supplies "Figure 1/2"),
  and a description.
- Pass 3: `./scan validate`: clean, every reference has its target.
- Displays counted page by page against the scan (128: 1, 129: 5, 130: 6, 131: 2, 132: 6, 133: 2,
  134: 4, 135: 8, 136: 4, 137: 6, 138: 7, 139: 4, 140: 4, 141: 2). The file has the same counts. Separately, the
  footnotes print 5 displays (PDF 130: 2, 133: 1, 139: 2); these are inline (see judgments).
- No macros added to `main.ptx`.

## Judgments for the reviewer

1. **Theorem numbering (PDF 131, 133, 138).** The article prints Satz 1, Satz 2 (a preliminary
   statement, PDF 131), Satz 2 again (the precise form, PDF 133, followed by its proof), Satz 2′
   (PDF 138), Satz 3, Satz 4. The build's shared block counter can only give 1, 2, 3, …, and
   `xsl/porism-*.xsl` treats only Roman-numeral titles as printed labels. If all six were theorems,
   Satz 3 and Satz 4 would print as 5 and 6. So:
   - Satz 1, the precise Satz 2, Satz 3 and Satz 4 are `theorem` blocks. The build numbers them 1, 2, 3, 4, as printed.
   - The preliminary Satz 2 (PDF 131) and Satz 2′ (PDF 138) are `paragraphs` titled "Satz 2" and
     "Satz 2′", with their italic words as `<em>`. This keeps the original's mix of italic and
     upright inside them.
   This breaks the standing rule that every printed Satz is a theorem block. A better fix would
   extend the XSL so that a title made only of digits and primes ("2", "2′") is shown as the
   number, as Roman titles are. Then all six could be theorems. Proposed under "Conventions to add".
2. **Upright insertions inside theorem statements.** Satz 1 (PDF 131): the statement is italic only up to
   "dessen Endpunkt x_1 ist."; the upright rest of the paragraph follows the block as a plain
   paragraph. Satz 3 (PDF 139): the clause "für die also die Punkte erster Art *sämtlich* … haben*)"
   is upright in the original, with only "sämtlich" italic. Satz 4 (PDF 140): "(nicht mit einem
   Lückenintervall identischen)" is upright. PreTeXt sets the whole statement in italic, so these
   upright parts come out italic. This is recorded in comments.
3. **δ_n, not ϑ_n (PDF 135, 138, 139).** In "D(b_n, x_2) = δ_n mit δ_n → 1" the glyph, zoomed to
   600 dpi, has a closed lower bowl with a hook rising to the right. The ϑ of ϑ_1 (PDF 129) has an
   open, curled loop, so this is read as δ. It is the same glyph on PDF 138 and PDF 139. Please confirm.
4. **Footnote displays set inline (PDF 130, 133, 139).** PreTeXt's `fn` admits no `md`; the schema
   check rejected one. The five displays in footnotes are inline `<m>`, each with a comment.
5. **Footnote marks inside displays.** On PDF 130, the mark `*)` is printed inside the last display,
   after "= ½". The footnote is placed straight after the display.
6. **Figures moved.** Fig. 1 (PDF 131) and Fig. 2 (PDF 134) are printed inside a paragraph. They
   follow the paragraph here, inside the proof.
7. **Detached proof of Satz 1.** "Beweis des Satzes 1:" (PDF 131) comes after the paragraphs of the
   preliminary Satz 2. It is a `proof` with `ref` pointing at Satz 1. The proofs of Satz 2 and
   Satz 3 ("Beweis:") follow their theorems directly. The argument after Satz 4 ("Der Beweis
   verläuft …", PDF 140) and the one after Satz 2′ ("Auch hier ist der Beweis …", PDF 138) have
   no run-in head, so they are plain paragraphs.
8. **Construction steps "1.", "2.", "3.", "n." (PDF 129–130)** are run-in labels of indented
   paragraphs, kept as text. The point classes "Punkte erster Art …" / "Punkte zweiter Art …"
   (PDF 130) are indented lines continuing one sentence, kept as three paragraphs as printed.
9. Side conditions such as "(0 < ϑ_1 < 1)" at the right of displays (PDF 139, 140) are set with
   `\qquad`, or with alignment columns in the two-line display.

## Looks wrong in the original (kept as printed)

- PDF 131: "wird nun aus der Mitte von e_{n−1} **des Intervalls** i_n herausgeschnitten" ("das Intervall" is meant).
- PDF 133, footnote `**)`: "Für **x_1** ∼ 0,10110 …", where the text calls points of the second kind x_2.
  The subscript was read at 600 dpi as a narrow 1.
- PDF 134: "bedeutet, **das** x_2 relativ dicht …" ("daß" is meant).
- PDF 136: "lim_{x = **x_1** ± 0} D(x, x_2) = 1". The argument concerns x_2. At 600 dpi the subscript
  is a narrow upright stroke, read as 1. **Please check on the scan; this changes the formula.**
- PDF 141: "D(l_n, **x_n**) < ε_n" in the second line, where the first line has D(p_n, x_2). Read at 600 dpi.
- PDF 130, footnote: "Es sei m eine ganze Zahl, für die 1 − 1/m > μ" (no verb after the clause), as printed.
- PDF 138: in Satz 2′ the overlined lim has no subscript, unlike the "n = ∞" in Satz 2.
  This is probably just a style choice, not a misprint; kept as printed.

## Faint marks (sensible reading kept, comment in the file)

- PDF 130, footnote: the "e" of "der Reihe nach" is blotted; read "der".
- PDF 133: a speck at the baseline after "nun" ("Es werde nun für jedes n") is not read as a comma.
- PDF 133: "W e ise" has a damaged e; read "Weise".
- PDF 140: a speck after "ähnlich" ("ganz ähnlich wie beim vorigen Satze") is not read as a full stop.

## Hyphenation joined at line ends

"solcher-gestalt" → "solchergestalt", "teilen-den" → "teilenden" (PDF 133); "wachsen-dem" →
"wachsendem" (PDF 135, as on PDF 132); "andern-falls" → "andernfalls" (PDF 136);
"Lücken-intervall(es)" → "Lückenintervall(es)" (PDF 131, 139, 140, as elsewhere); "Grenz-werte",
"den-selben", "be-zeichnet", "allge-meinen", "Eigen-schaft", "Er-gänzung", "heraus-geschnitten",
"Inter-valle", "be-stimmten", "ver-schiedenen", "um-gekehrt", "er-ledigende", "hin-reichende",
"kon-vergiert", "natür-lich", "ge-legenes", "ent-sprechende" joined. "(Lücken-)Intervalles" (PDF 133) and
"rechts- und linksseitigen" (PDF 128) keep their hyphens as printed mid-line.

## Conventions to add

- **≦ / ≧** (old forms with a doubled bar): write `\leq`, `\geq` (Weyl's entry already does).
- **Overlined lim** (upper limit): write `\limsup` (with the printed subscript where there is one).
- **≷** (α ≷ β, PDF 128): `\gtrless`.
- **Decimal comma** in dyadic fractions: `0{,}10110\cdots`.
- **Ordinal superscripts** ("n^te Schritt", "n^ten Stelle"): `n^{\text{te}}`, `n^{\text{ten}}`, `n^{\text{ter}}`.
- **Displays in footnotes**: inline `<m>` with a comment, since `fn` holds no `md`.
- **Lim subscripts** "x = x_0 ± 0", "n = ∞" as printed: `\lim_{x = x_0 \pm 0}`, `\lim_{n = \infty}`.
- **Arabic and primed theorem labels** (Satz 2 printed twice, Satz 2′): the build cannot show them.
  I propose that the porism XSL treat a title made only of digits and primes as the printed number, as
  it treats Roman numerals. Until then, see judgment 1.
- **ϑ vs δ in Knopp**: ϑ has an open curled loop (PDF 129, ϑ_1); δ a closed bowl with a rising hook (PDF 135).

## Renumbered divisions

None. § 1 and § 2 are PreTeXt sections 1 and 2 (untitled), `knopp-1916-sec-1`, `knopp-1916-sec-2`.

## References

All internal: `§ 1`, `§ 2`, `Satz 1`, `Satz 2`, `Satz 2′`, `Figur 1`, `Figur 2`, `Fig. 2` are `xref`s with
the printed words as custom text. "der Satz 1" inside the italic phrase on PDF 137 ("so gilt
unverändert der Satz 1") is left as text, to keep the italic. "Beweis des Satzes 1" in the proof of
Satz 2 (PDF 135) is also left as text. No references to other entries.
