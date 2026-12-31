# Notes: add-ch6 (Additions, Chap. VI, Of Double and Triple Equalities)

## What was done
- Read the job, skill (SKILL.md, scans.md, pitfalls.md) and `transcription/conventions.md`.
- Pass 1: manifest written (`manifest.md`). Pages PDF 581-583; the entry starts at the
  "CHAP. VI." heading on PDF 581 (the paragraph above it, "In the Memoirs for 1770 ...
  (Art. 52).", is the end of add-ch5 and is left out; no `left-out.yml` needed).
- Pass 2: prose from `./scan pagetext` checked against zooms of every paragraph; all
  mathematics read from 300-500 dpi zooms. Articles 61-63 as `paragraphs` per conventions.
- Pass 3: `./scan validate` clean; every reference has its target.
- 13 displays on the pages, 13 `md` in the file (581: 2, 582: 7, 583: 4).

## Judgments for the reviewer
- PDF 581: "dt² = bu² + ad − bc, and (dt)² = dbu² + (ad − bc)d;" stands on a line of its
  own (indented like a paragraph opening), so it is a display, with "and" as `\text`.
- PDF 582: "x = (u²−c)/d." and "hx + ky = s²," stand on lines of their own (the first at the
  left margin, the second aligned under the preceding formulas): set as displays.
- PDF 583: the fractions at the start of lines ("(az²−c)/(ad−cb) t² = 1 ; and, consequently,
  ...", "(ak−bh)/(ad−cb) = e, we shall have", "have, a(fm²−2gm+ef)² ... = □, where the un-")
  run on in the text line, so they are inline `m`.
- PDF 582: "the square x′²" and "a + bx′ = □", "c + dx′ = □": the prime is printed above the
  x; written as an ordinary prime (`x^{\prime 2}`, `x'`) per conventions.
- PDF 582: a small dot after "β(m² − c)" before "×" in the long display; taken as a speck
  and omitted (comment in the source). If it is a printed period, it changes nothing.
- PDF 582: "(See Chap. IX.)": the target is uncertain. Probably Euler's Part II, Chap. IX
  (`p2-ch9`, rendering rational √(a + bx + cx² + dx³ + ex⁴), where further solutions are
  found from a known one); possibly Additions Chap. IX (`add-ch9`). Written as printed with
  an `XREF` comment saying "probably p2-ch9"; a reviewer should settle it.
- References "Art. 57" (twice, PDF 582 and 583) point to add-ch5 (not yet transcribed):
  printed words with `<!-- XREF: add-ch5, Art. 57 -->`.
- Terms: "simple equality" and "double equality" (PDF 581) marked `<term>`.
- α, β, γ (PDF 582) read as Greek by shape, against Latin a in the same display pair.

## Looks wrong in the original (kept as printed)
- PDF 582: the paragraph ending "which are similar to the preceding," ends with a comma
  (`As printed` comment).
- PDF 583: e is defined as (ak − bh)/(ad − cb), but the equality it is used with is
  (az² − c)/(ad − cb) = □, and the final expression contains both e and c. Transcribed
  exactly as printed (zoomed at ~500 dpi: the letters are e and c as given); not marked as
  a misprint, since it may be the author's own choice. Reviewer may wish to look.

## Unreadable
Nothing.

## Renumbered divisions
None.

## Conventions to add
- A system of formulas closed by a right brace and "= □" (PDF 582): written
  `\left.\begin{array}{l} ... \end{array}\right\} = \square`.
