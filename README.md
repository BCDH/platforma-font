# Platforma Sans

Platforma Sans is a Unicode font family derived from Open Sans and prepared for [Raskovnik](https://raskovnik.org/), a digital platform for Serbian lexicography and historical language resources.

It extends Open Sans for dictionary text that mixes modern Serbian Cyrillic and Latin scripts, historical Cyrillic material, etymological notation (including Greek), and dense combining-diacritic typography.

Current release: **Version 1.003**.

## Files

This repository contains public release files:

- `PlatformaSans-Regular.ttf`
- `PlatformaSans-Bold.ttf`
- `PlatformaSans-Italic.ttf`
- `Platforma Sans Regular.pdf`
- `Platforma Sans Bold.pdf`
- `Platforma Sans Italic.pdf`

The PDF files are repertoire specimens for the matching TTF files. They list the encoded characters in each style and are useful for checking coverage and visual shape.

## Unicode Coverage

Platforma Sans covers the core character repertoire needed by Raskovnik dictionary data, including:

- Basic Latin and Latin-1 text;
- Latin Extended-A and selected Latin Extended-B characters;
- spacing modifier letters and combining diacritics;
- Greek and polytonic Greek characters used in scholarly material;
- modern Cyrillic;
- Cyrillic Supplement;
- historical Cyrillic letters and signs;
- Cyrillic Extended-A and selected Cyrillic Extended-B characters;
- General Punctuation;
- Superscripts and Subscripts;
- Currency Symbols;
- Letterlike Symbols;
- Number Forms;
- selected Mathematical Operators.

For the exact repertoire, consult the included PDF specimen for each style.

## Relation to Open Sans

Compared with the current Google Fonts Open Sans, Platforma Sans is now a specialized fork rather than just “Open Sans with a few additions.”

Current Open Sans has moved on: it is a modern variable OFL family with wider general-purpose coverage, especially Hebrew and subscript/superscript characters. Platforma Sans remains more useful for our purposes because it contains historical Cyrillic and combining-mark support that Open Sans still does not have.

**Counts**
| Style | Platforma Sans | Current Open Sans | Common | Only Platforma | Only Open Sans |
| --- | ---: | ---: | ---: | ---: | ---: |
| Regular | 961 | 1010 | 894 | 67 | 116 |
| Bold | 926 | 1010 | 894 | 32 | 116 |
| Italic | 963 | 1010 | 892 | 71 | 118 |

### Specific Cyrillic Coverage

Platforma Sans has specific historical Cyrillic and superscript Cyrillic coverage. For visual inspection of these shapes, use the included PDF specimens; GitHub's Markdown renderer does not use Platforma Sans and cannot display all the combining Cyrillic marks correctly.

- `U+2DE0..U+2DFF`: Cyrillic Extended-A combining superscript letters
- `U+A640/U+A641`: `Ꙁ ꙁ` Zemlya
- `U+A642/U+A643`: `Ꙃ ꙃ` Dzelo
- `U+A644/U+A645`: `Ꙅ ꙅ` Reversed Dze
- `U+A648/U+A649`: `Ꙉ ꙉ` Djerv
- `U+A64A/U+A64B`: `Ꙋ ꙋ` Monograph Uk
- `U+A64C/U+A64D`: `Ꙍ ꙍ` Broad Omega
- `U+A650/U+A651`: `Ꙑ ꙑ` Yeru with Back Yer
- `U+A656/U+A657`: `Ꙗ ꙗ` Iotified A

Combining Cyrillic signs and marks:

- `U+0487`: `҇` Combining Cyrillic Pokrytie
- `U+A678..U+A67B`
- `U+A69E`: `ꚞ`

Raskovnik-relevant combining marks:

- `U+0305`: `̅` Combining Overline
- `U+0311`: `̑` Combining Inverted Breve
- `U+0342`: `͂` Combining Greek Perispomeni
- `U+0343`: `̓` Combining Greek Koronis
- `U+0344`: `̈́` Combining Greek Dialytika Tonos
- `U+0360`: `͠` Combining Double Tilde

Greek presentation/breathing marks:

- `U+1FBD`: `᾽`
- `U+1FCD`: `῍`
- `U+1FCE`: `῎`
- `U+1FFE`: `῾`

Other:

- `U+2114`: `℔` L B Bar Symbol

### Current Open Sans Coverage

Current Open Sans includes glyphs Platforma does not, especially:

Hebrew:

- `U+05B0..U+05C7`: Hebrew points and punctuation, e.g. `ְ ֱ ֲ ֳ ִ ֵ ֶ ַ ָ ֹ ֻ ּ ֽ ־ ׁ ׂ ׇ`
- `U+05D0..U+05EA`: `א ב ג ד ה ו ז ח ט י ך כ ל ם מ ן נ ס ע ף פ ץ צ ק ר ש ת`
- `U+FB2A..U+FB4B`: Hebrew presentation forms, e.g. `שׁ שׂ שּׁ שּׂ אַ אָ אּ בּ גּ דּ הּ וּ זּ טּ יּ ךּ כּ לּ מּ נּ סּ ףּ פּ צּ קּ רּ שּ תּ וֹ`

Subscripts and superscripts:

- `U+207A/U+207C/U+207D/U+207E`: `⁺ ⁼ ⁽ ⁾`
- `U+2080..U+208E`: `₀ ₁ ₂ ₃ ₄ ₅ ₆ ₇ ₈ ₉ ₊ ₌ ₍ ₎`
- `U+2095..U+209C`: `ₕ ₖ ₗ ₘ ₙ ₚ ₛ ₜ`

Additional Latin and phonetic characters:

- `U+01EA..U+01ED`: `Ǫ ǫ Ǭ ǭ`
- `U+0259`: `ə`
- `U+1E9E`: `ẞ`
- `U+A7B3..U+A7B5`: `Ꭓ Ꞵ ꞵ`
- `U+AB53`: `ꭓ`

Additional combining marks:

- `U+0312`: `̒`
- `U+0326`: `̦`
- `U+0328`: `̨`

Other symbols:

- `U+20AA`: `₪`
- `U+2215`: `∕`
- `U+1FDE`: `῞`

### Bottom Line

Current Open Sans is broader for general modern web typography. Platforma Sans is still more appropriate for Raskovnik because it contains historical Cyrillic letters, Cyrillic superscript combining letters, and specialized combining marks that Open Sans does not cover.

A rebase onto current Open Sans would need to deliberately port the Platforma-specific Cyrillic and mark-positioning layer. Otherwise we would lose the exact functionality Raskovnik needs.

## License

Platforma Sans is licensed under the [Apache License, Version 2.0](LICENSE).
