# Notes: add-ch3 (Additions, Chap. III), printed pp. 530-534, PDF 564-568

## What was done
- Pass 1: read the five pages and wrote `manifest.md` (4 articles, 42-45; 12 displays; no figures).
- Pass 2: prose from `./scan pagetext` checked against zooms of every paragraph; every formula
  read from 300-dpi zooms (the Bachet formulas, PDF 567-568, at about 500 dpi).
- Pass 3: `./scan validate` is clean; every reference has its target.
- Displays per page, in the scan and the file: 564: 3, 565: 3, 566: 2, 567: 3, 568: 1 (12).
- The entry stops at the end of Art. 45 on PDF 568, before "CHAP. IV." (add-ch4). No other
  text on the entry's pages was left out, so there is no `left-out.yml`.

## Looks wrong in the original (kept as printed, with an "As printed" comment)
- PDF 567, Bachet's formulas: (εd ± 1)/c = δ. The pattern of the other quotients
  ((δc ∓ 1)/d, (γb ± 1)/c, (βa ∓ 1)/b) calls for e in the denominator. The zoom clearly shows c (no bar).
- PDF 568, the odd case: (εd ± 1)/c = δ again, where e seems to be meant.

## Faint or broken marks (kept at their sensible reading)
- PDF 565: "among" (the n is broken and looks like "ri"; the OCR reads "amorig").
- PDF 568: a speck above the e in (ζe ∓ 1)/f. Read as plain e.

## Judgments for the reviewer
- Articles follow conventions.md: `paragraphs` `add-ch3-art-N`, titled with the number.
  "Example." (Art. 44, PDF 566) and "Scholium." (Art. 45, PDF 567) stay as italic run-in words
  inside the article (`em`), because a `paragraphs` cannot hold an `example` or `remark` block.
- The bracketed "[APPENDIX TO CHAP. I.]" under the title (PDF 564, small capitals) is a plain
  `p` written in ordinary case, with "Chap. I." an `xref` to p2-ch1. This follows the convention
  for Section headings and is not a settled rule. The survey says each Additions chapter has such a
  note, so other entries should treat it the same way: **Conventions to add**.
- References:
  - "Chap. I. of the preceding Treatise" (PDF 565, 566) is an `xref` to p2-ch1.
  - "Art. 14, Chap. I." (PDF 566) is `XREF: p2-ch1, Art. 14`. This assumes Part II numbers its
    articles from 1, which the Chap. I reference supports.
  - "same as that of Chap. I." (PDF 568) is also linked to p2-ch1 (Euler's method, as in Art. 43).
    It could be read as the Additions' Chap. I (add-ch1). Please check.
  - Arts. 4, 10, 12, 20 point to add-ch1 and Art. 23 to add-ch2. Add-ch2 begins with Art. 23 on
    PDF 530, so these are certain as far as the article ranges go.
- The continued division on PDF 566 is one display: an `array`, with `\hphantom` offsets for the
  staircase and `\underline` for the printed rules. The layout is approximate.
- The quotients and convergents (PDF 567) are a two-row display, with the small fractions as
  `\tfrac`.
- Greek: α, β (PDF 564, 566) and ε, δ, γ, ζ (PDF 567-568) were settled by shape on the zooms.
  ε is the printed rounded form, written `\varepsilon`.
- The title's mixed italic and roman words are typography, so the title is plain.
- *Problemes plaisans et delectables* (PDF 567) is a `pubtitle`, unaccented as printed.

## Renumbered divisions
None.

## Conventions to add
- The bracketed "[APPENDIX TO CHAP. N.]" note under an Additions chapter title: a plain `p`
  directly after the `title`, written in ordinary case, with the chapter reference an `xref`.
