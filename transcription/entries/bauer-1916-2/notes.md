# Notes: bauer-1916-2, Über zusammengesetzte Zahlkörper (Michael Bauer)

Printed pages 357–361, PDF 47–51. The whole entry is transcribed, from the title on PDF 47
to footnote *) on PDF 51. The rest of PDF 51 holds only a rule and the signature line,
both left out.

## What was done

- Pass 1: read every page image with `./scan pagetext 47 51` and `./scan lines`; manifest
  in `manifest.md`.
- Pass 2: prose from the OCR checked line by line against 300-dpi zooms; all mathematics
  read from zooms (600 dpi for subscripts, bars and the ν).
- Structure: six untitled articles 1.–6. → `section` with `<title/>`
  (`bauer-1916-2-sec-1` … `-sec-6`). Sätze I, I*, II, III → `theorem` with the bare
  numeral as `title` (`bauer-1916-2-satz-I`, `-satz-I-star`, `-satz-II`, `-satz-III`).
  The page prints no "Satz" heading, only "I.", "I*." etc. at the start of the paragraph.
- Equations (1)–(5) are `number="yes"` (consecutive run). (4*) and (4**) are hand-tagged
  `\tag{4*}`, `\tag{4**}`. References to them are `xref`s.
- Five footnotes (Hilbert, Weber, Hensel on PDF 48; Dedekind on PDF 49; one on PDF 51).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count per page agrees with the scan: PDF 47: 7, 48: 9, 49: 9, 50: 12, 51: 6.
  (The two-line display at the top of PDF 50 is one `md` with two `mrow`s; so are the two
  relations of Satz I and of Satz I* on PDF 47.)

## Judgments for the reviewer

- PDF 47–48: the theorem statements. Satz I runs from "Es bestehen die Relationen" to "sind
  positive ganze rationale Zahlen." (the definition of (g_1, g_2) and of t is inside it).
  Satz I* is only its two relations. The paragraph "In dem speziellen Falle … e = e_1 e_2."
  at the top of PDF 48 is taken as commentary after I*, not part of it. It begins flush
  left, as any text after a display does, so the layout does not settle this.
- PDF 47, 48, 49, 51: the side labels "(i = 1, 2)" are set in the display after `\qquad`.
  The page prints the sign almost like a dash; read as "=".
- PDF 47: in "und endlich in G" the G is printed upright (roman), unlike every other G.
  Transcribed `<m>G</m>`, with a comment.
- PDF 50, § 6: "ein Körper ν^ten Grades": I read the letter as Greek ν by its shape (a tall
  left stroke, a pointed foot), and the same letter appears in n = n_1 n_2/ν and in (5).
  The entry has no italic Latin v to compare it with. Reviewer please confirm.
- PDF 50: "e = n/fg·" ends with a full stop set at mid-height. It is transcribed as a
  full stop, with a comment.
- PDF 51: the footnote mark *) is printed inside the display e/e_i = n/(n_i h_i) *).
  PreTeXt allows no footnote inside a display, so the `fn` comes right after the display
  (with a comment).
- "mod." is written `\ (\text{mod. } X)` throughout, so that the full stop is kept (book
  convention for ≡ / "mod.").
- Article titles in footnotes are `articletitle`, journals `pubtitle` (as in weyl-1916).

## What looks wrong in the original (kept as printed)

- PDF 49, § 2: "die … inkongruenten Repräsentanten der Elemente von 𝔔". Zoomed at 600 dpi,
  this 𝔔 has no bar, though the decomposition just above is of 𝔔̄. Kept as printed
  (`\mathfrak{Q}`), with a comment.
- PDF 49, § 3: the display "(𝔊_i, ℌ) bzw. (𝔊_i, ℌ)" prints the two pairs identically, with
  no bar over either ℌ. From (2) and the text one expects the first to be the inertia
  group ℌ̄ (a_i belongs to g = g_i a_i). The first pair has taller parentheses, which
  might mean a lost bar, but none can be seen at 600 dpi. Kept as printed, with a comment.
- PDF 50, § 5: "Bekanntlich ist in diesem Falle die Gruppe ℌ eine zyklische Gruppe" and the
  display "(𝔊_i, ℌ)": no bar over ℌ. Later "Bildet die Gruppe ℌ̄" has one. Kept as printed.

## OCR errors corrected (the page is clear)

"Zw einem" → "Zu einem" (a speck after the u), "Primidenl" → "Primideal", "s0" → "so",
"Fulle" → "Falle", "Joum." → "Journ.", "$." → "S.", "bekomn :" → "bekommt". In the last,
the letters are broken in the print, and a comment records it.

## Unreadable

Nothing.

## Renumbered divisions

None. The articles 1.–6. are sections 1–6, numbered as printed. The in-text references
"unter 2." (PDF 49) and "Satz I.", "III.", "I., I*.", "II." are `xref`s with
`text="custom"` and the printed label.

## Conventions to add

- Bauer's second paper (PDF 47–51) uses the Fraktur capitals 𝔔 (`\mathfrak{Q}`, a group),
  𝔄 (`\mathfrak{A}`, subgroups) and 𝔊, ℌ as in the first paper. The inertia group is
  ℌ̄ (`\overline{\mathfrak{H}}`), and the subgroup 𝔔̄ is `\overline{\mathfrak{Q}}`. Latin
  italic Q̄_i, Q (group elements) are kept apart from Fraktur 𝔔.
- "(mod. X)" in displays: `\ (\text{mod. } X)` rather than `\pmod`, which drops the full
  stop.
- Equation labels with stars, (4*), (4**): `\tag{4*}`, `\tag{4**}`.

## Macros

None added.
