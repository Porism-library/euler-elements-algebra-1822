# Notes: add-ch4 (Additions, Chap. IV), printed pp. 534-537, PDF 568-571

## What was done

- Pass 1: read the four pages (PDF 568-571), wrote `manifest.md`.
- Pass 2: wrote `source/entries/add-ch4.ptx`, from the heading "CHAP. IV." (PDF 568, after the
  end of add-ch3) to just before "CHAP. V." (PDF 571). Prose from `./scan pagetext`, checked
  against the page images. Every display, and each doubtful letter, read on zooms (300 dpi,
  900 dpi for the doubtful ones). Three articles (46, 47, 48) as `paragraphs`, per conventions.md.
  Page comments for pp. 534, 535, 536, 537.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Nothing to leave out: the shared pages hold only this entry and its neighbours, so there is no
  `left-out.yml`. No figures, no new macros.

Displays per page: PDF 568: 4; 569: 2; 570: 2; 571: 0. The file has the same 8.

## Title

The scan prints "Equations **with** two unknown Quantities" (PDF 568). The job and survey have
"of two". The title follows the scan, and the `Original` comment keeps the job's wording, with a
note.

## Looks wrong in the original (kept as printed, with an `As printed` comment)

- PDF 568, Art. 46: `q = c + cx + gx² + kx³ +, &c.` The second coefficient should be *e*: the
  denominator of y just above has c + ex + .... At 900 dpi the letter is plainly *c*, with no loop.
- PDF 568: the heading "[APPENDIX TO CHAP. III." has no closing bracket.
- PDF 571, Art. 48: `x = ny − az`. This should be *cz*, as in `x = ny − cz` on PDF 570. Zoomed:
  italic *a*.
- PDF 570: `n = n′ ∓ μc` is printed with ∓, while PDF 569 has n ± μc. This is kept with no comment,
  because it may be intended.
- PDF 571: "if y′ and c were a common measure β" (presumably "had"). This is kept with no comment.

## Faint or broken marks, read at their sensible reading (with a comment)

- PDF 568: in `A + Bp` the + has a broken vertical stroke and looks like ÷ over +. PDF 570 has the
  same in `a + bx + dx² +`. Both are read as +.
- PDF 568: in the title, "docs not" is read as "does". The e is worn to a c, and the "c" of
  "excecd" in the next line is the same. Also on PDF 568, "will bc rational" is read as "be".
- PDF 570: "w re" is read as "were", and "a + ln + dn²" as "a + bn + dn²" (b broken).
- PDF 568, Art. 46: the exponent in `kx³y` (the last term of the general equation) is broken. It
  could be a 3 or a 2. It is read as 3, matching the `kx³` of the denominator. **A reviewer should
  check this**, because the reading changes the mathematics.

## Judgments for the reviewer

- PDF 568: the heading "[Appendix to Chap. III." links to `p2-ch3`, Part II Chap. III ("Of Compound
  Indeterminate Equations, in which one of the Unknown Quantities does not exceed the First
  Degree"). This follows add-ch3's practice.
- PDF 570, Art. 48: "by the method of Chap. III." links to `add-ch3`, the Additions' own Chap. III
  on equations of the first degree with two unknowns. The equation solved there,
  x = ny − cz, is of that kind. This is **probably** right but not certain: Part II Chap. III
  (`p2-ch3`) is the other candidate.
- PDF 570: "the method of the preceding Article" links to `add-ch4-art-47`.
- PDF 570: Lagrange's memoir title, *Nouvelle Methode pour resoudre les Problemes indeterminés*,
  is printed in italic. It is marked `pubtitle` (not `articletitle`, which would add quotation
  marks the print lacks). Its accents are as printed: only "indeterminés" has one.
- PDF 569: the book's 7-shaped sign and ∠ are written `>` and `<`, per conventions.md.
- Small capitals A to G are written `\mathrm{A}` and so on, per conventions.md.
- "&c." inside a display is written `\text{ \&c.}` after the printed "+,".
- The display "a + bx + ... + kx³y +, &c." is followed in print by "= 0 be proposed" at the start of
  the next text line. The display holds the series, and "= 0" is inline math at the start of the
  following text.

## Renumbered divisions

None.

## Conventions to add

- How "&c." is written inside mathematics: `\text{ \&c.}`, keeping the printed comma in "+, &c.".
- Memoir and article titles that the print sets in italic go in `pubtitle`.
