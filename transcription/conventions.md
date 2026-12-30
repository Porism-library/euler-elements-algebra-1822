# Transcription conventions: Elements of Algebra

One reading of every glyph for the whole book, so that entries transcribed separately agree.
Started from the survey's glyph census; reviewers add rules and settle open ones here.

The places in the scan these rules were read from are pictured in the catalog: `surveys/euler-elements-algebra-1822-glyphs.png`.

## Glyphs

- **a / α**: Italic a is a narrow italic with a closed bowl and an upturned tail; α is wider and lower, an open fish shape whose right stroke crosses out to the right. α appears only in the Additions (also β, γ, δ), where both occur together, e.g. a − α. Write: `a, \alpha`. (see PDF 500)
- **small capital A, B, P, Q, T, V / italic letters**: The Additions set certain letters as upright small capitals, the height of a lower-case x and slightly wider (A, B, C, P, Q, T, V, E, D, L, M, N). They stand for quantities distinct from the italic lower-case letters (T beside italic t, V beside italic u and v). Keep them distinct, and write each the same way throughout. Write: `\mathrm{A}, \mathrm{T} (small capitals) vs a, t (italic)`. (see PDF 545, 596)
- **prime set above the letter**: When a primed letter also has an exponent, the Additions put the prime(s) above the letter and the exponent at the right; this means the primed quantity raised to the power, (Q′)². Write it as an ordinary prime with the exponent. Write: `\mathrm{Q}^{\prime 2}, t^{\prime 2}`. (see PDF 545, 588, 596)
- **7-like sign / ∠ (greater / less)**: The book's own inequality signs: a sign shaped like a 7 (a horizontal stroke and a slanting stroke) means 'is greater than'; ∠, the angle turned the other way, means 'is less than' (footnote, PDF 386). They are distinct from the ordinary angle and from the digit 7 by context: always between two quantities. Transcribe them by their meaning. Write: `>, <`. (see PDF 386, 588)
- **× / x**: The multiplication sign × is upright, a symmetric cross set on the line of the minus sign; italic x has curled, unequal strokes and sits on the baseline. Write: `\times, x`. (see PDF 401)
- **□ (a square)**: A small open square standing for 'a square number' ('as it must be a □ [square]'), also in equations like 1 + x = □. Write: `\square`. (see PDF 401)
- **raised decimal point**: Decimals are printed with a point raised to mid-height, 0·25. The raised point is the period's typography, not a different sign: write an ordinary decimal point (this replaces the earlier `0{\cdot}6666666`, and agrees with the standing rule for printed numbers). Write: `0.6666666`. (see PDF 206)
- **√( ) radical with bracketed radicand**: The radical sign is usually printed without a vinculum and followed by a parenthesised radicand, √(3n² + 1); sometimes a short vinculum is used instead. A reviewer should choose one way to write the bracketed form (\surd(3n^2+1) to keep the print, or \sqrt{3n^2+1}) for all entries. Write: `\surd(3n^{2}+1) or \sqrt{3n^{2}+1}`. (see PDF 387) **Not settled: a reviewer decides; until then, flag each occurrence.**
- **ρ / p, θ, ψ, ξ (Greek in the Additions)**: Greek ρ is used as a superscript index (D^ρ, D^{ρ+1}, θ^ρ) in Additions Chap. VII; it has a rounder bowl and a straight tail that descends from the left of the bowl, while italic p has a slanting stem and serif. θ, ψ, ξ also occur here. Write: `\rho, p, \theta, \psi, \xi`. (see PDF 591)

## Structure

- **Numbered articles**: Articles are numbered straight through each Part (Part I: 1-801), not per chapter. Each article is a `paragraphs` with `xml:id` `<entry>-art-N` and the printed number as its `title` ("2", "3", ...), preceded by `<!-- Original: Art. N -->`; the first article of a Part, printed ARTICLE I. on its own line, has the title "Article I". A paragraph run on inside an article stays a `p` in that `paragraphs`. A reference to an article in the same entry is an `xref` with `text="custom"` and the printed words ("Art. 176"); one into another entry is the printed words with `<!-- XREF: <entry>, Art. N -->`. (see PDF 35-36)
- **Section headings of a Part**: A heading SECTION N. with its title stands over several chapters, and the book's structure has no division for it. It opens the first chapter of that Section as a plain `p` directly after the chapter's `title`, written "Section N. Title." without the heading's decorative italics, preceded by `<!-- Original: SECTION N. ... (heading of Section N of Part M, printed above CHAP. K) -->`. Running heads (SECT. I.) are not transcribed. (see PDF 35)
