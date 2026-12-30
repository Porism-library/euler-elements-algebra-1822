# Notes: s1-ch1, Chap. I. Of Mathematics in general (printed pp. 1-2, PDF 35-36)

## What was done

- Read the job, the conventions, the survey and the skill (SKILL.md, scans.md, pitfalls.md,
  identifiers.md).
- Pass 1: manifest in `manifest.md`.
- Pass 2: the chapter in `source/entries/s1-ch1.ptx`: Articles 1-7 and the footnote to
  Art. 5. Prose from `./scan pagetext`, checked line by line against the page images and a
  300-dpi zoom of the middle of PDF 36. The OCR was nearly clean (corrected: "hut" for
  "but", "seience" for "science", ". 7" and ".methods" from specks, "‘This" for "This",
  the drop cap "W uatever").
- Pass 3: `./scan validate` is clean, every reference has its target.
- No displays on either page (0 in the file); no figures; no macros added; no cross-references.

## Judgments for the reviewer

1. **Article markup (PDF 35-36).** No other entry was transcribed when this was written, so
   I chose: each numbered article is a `paragraphs` with `xml:id` `s1-ch1-art-N` and the
   printed number as its `title` ("2", "3", ...). Articles run straight through Part I
   (1-801), so PreTeXt section numbers (1.1, 1.2, ... per chapter) would not show the
   printed numbers that the text cites ("Art. 176"). A reference to an article is then an
   `xref text="custom"`. The first article, headed ARTICLE I. on its own line, has the
   title "Article I". See "Conventions to add".
2. **Section I heading (PDF 35).** "SECTION I. Of the different Methods of calculating
   Simple Quantities." is printed above Chap. I, but `main.ptx` has no division for the
   Sections of Part I and the heading belongs to neither this chapter nor part-1's title.
   I left it out and listed it in `left-out.yml`. A reviewer may want the Sections in the
   book's structure (or the heading kept somewhere, e.g. as a comment/introduction).
   The half-title ELEMENTS OF ALGEBRA and PART I. heading above it are taken to be part-1's.
3. **Terms.** `term`: magnitude, quantity (Art. 1, italic); Mathematics (Art. 2, defined in
   roman: "Mathematics, in general, is the science of quantity"); measure, unit (Art. 4,
   italic); Analysis, Algebra (Art. 5, roman, "is called"); Arithmetic (Art. 7, roman,
   "Arithmetic ... is the science of numbers properly so called"); and in the footnote
   Analysis, Algebra ("By the term Analysis, they understand ..., and by Algebra, the
   instrument"). The italic phrases "science of quantity" (Art. 2) and "science of numbers
   properly so called" (Art. 7) are `em`. The first italic "Analysis and Algebra" in the
   footnote (a mention) is `em`.
4. **"his Algebra" (footnote, PDF 36)** is printed in roman but names Bezout's book, so it
   is a `pubtitle`.
5. **Footnote mark (PDF 36)**: printed "Algebra *." with a space; the `fn` follows
   "Algebra" directly, before the full stop.
6. Small capitals of the drop-cap word WHATEVER (PDF 35) transcribed "Whatever".
7. Line-end hyphenations joined: dif-ficult, dif-ferent, mag-nitude (twice), ex-pressed,
   ex-tends; none is a hyphenated compound.

## Looks wrong in the original

Nothing. A stray dot before the numeral "7." (PDF 36) is a speck, not transcribed.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- Numbered articles: a `paragraphs` per article, `xml:id` `<entry>-art-N`, `title` the
  printed number (first article of a Part: "Article I"), with `<!-- Original: Art. N -->`;
  references to articles as `xref text="custom"` with the printed words.
- Note: the conventions file writes a raised decimal point as `0{\cdot}6666666`, which
  conflicts with the reviewers' standing rule (raised decimal point becomes an ordinary
  point). Not needed in this chapter; a reviewer should reconcile the two.
