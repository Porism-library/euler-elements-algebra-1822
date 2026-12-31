# Notes: additions-advertisement

## What was done
- Read PDF 497-499 (images and OCR); transcribed the Advertisement from its heading on
  PDF 497 to just before "CHAPTER I. ON CONTINUED FRACTIONS." on PDF 499, with its five
  footnotes. Prose from the OCR checked against the page images; footnote formula on PDF 499
  read from zooms at 300 and 600 dpi.
- `./scan validate`: clean; every reference has its target.
- The part heading "ADDITIONS BY M. DE LA GRANGE." on PDF 497 belongs to the part
  `additions` (entry before), so it is not transcribed here and not in left-out.yml.
- No displays on any of the three pages; none in the file.

## Looks wrong in the original (kept as printed)
- PDF 499, last paragraph: "revive a tase for this branch": "taste" meant. Zoom confirms
  the page prints "tase". Marked `<!-- As printed -->`.

## Faint marks
- PDF 498, line 2: "except M.' Euler": a speck after "M."; read as "M. Euler".

## Judgments for the reviewer
- PDF 497-498, footnote ‖: two paragraphs in the original ("The problems and theorems ..."
  and "There are also to be found ..."), run together since `fn` holds no `p`; a comment
  marks the break.
- PDF 499, footnote *: the radicals are printed √(…) with a bracketed fraction and no
  vinculum. Written `\surd\left(\frac{a^{2}-x^{2}}{3}\right)` and
  `\surd\left(\frac{bc+yx}{2}\right)`, keeping the print, pending the unsettled radical
  convention in conventions.md. The exponent in `3xy^{3}` read as 3 at 600 dpi (small,
  but distinct from 2). The first term printed "ax" with a slightly bolder x; read as
  plain italic x.
- Terms: "Indeterminate Analysis" and "Diophantine Algebra" (PDF 497, "or what is commonly
  called the ...") marked `<term>`, the second also `<em>` since it is italic. "functions"
  (PDF 499) marked `<term>` because the footnote attached to it defines the word.
- Pubtitles: "Commentary on Diophantus" (Bachet's work, roman type), "Remarks" (Fermat's,
  italic), "Petersburg Commentaries" / "Commentaries of Petersburg" (roman), "Opera
  Mathematica" (italic), "Memoirs of the Academy of Berlin" (roman). The reviewer may
  prefer to leave the roman ones unmarked.
- References to chapters are `xref text="custom"` keeping the printed words: "Chap. 3" →
  add-ch3; "8th", "9th", "10th chapters" → p2-ch8/9/10; "13th chapter" → p2-ch13 (the
  "preceding Treatise" = Euler's Part II, whose chapters VIII-X and XIII match the
  subjects); "first Chapter" → add-ch1; "last Chapter" → add-ch9.
- Page comment for page 465 sits inside the paragraph, at "in-|determinate"; for page 464
  the footnote's continuation is marked by a comment inside the footnote.

## Renumbered divisions
None.

## Conventions to add
- The radical with bracketed radicand remains unsettled; this entry used `\surd\left(...\right)`.
