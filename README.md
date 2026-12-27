# MacRomanCmapBerth

[配布ZIPをダウンロード](./MacRomanCmapBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Exact, reversible addition of Unicode BMP character maps to a narrow
class of Mac Roman-only, static TrueType fonts. It reuses existing glyph
IDs, outlines, metrics and names. It retains the original Mac Roman
format-0 subtable bytes, appends shared Unicode format-4 mappings, updates
Unicode-specific OS/2 fields and rebuilds required sfnt checksums.

This tool does not design letterforms, convert arbitrary encodings,
guess historical character-set editions, replace Unicode conflicts,
or bypass font rights. Examples are original synthetic trapezoids, not
real typefaces or third-party glyphs.

日本語（配布ZIP内: README.ja.md）

## Why

OpenType identifies older Macintosh Roman cmap subtables with platform
1, encoding 0. Format 0 maps byte values to 8-bit glyph IDs. Modern
software often expects a Unicode cmap. A generated simple Mac-only
TrueType preflight gave an empty fc-query Unicode charset, while an
independently generated Unicode-added reference gave 41 c4 e9. The
Pillow preflight bounding boxes did not discriminate here (common
advance metrics); the subsequent formal tests compare actual glyph
bitmaps and explicit FreeType character indices.

The selected authority is Apple ROMAN.TXT c02 (2005 update, Mac OS 8.5+
Euro edition). Historical variants are not guessed: 0xDB maps to
U+20AC, whereas the older currency-sign variant differs. The GNU iconv
MACINTOSH mapping observed independently agrees for the supported
codes except 0xC6 (U+0394 there, U+2206 under selected Apple mapping).
The explicit version governs that difference.

General font editors and fontTools can build or alter character maps.
This narrower tool adds a byte-preserving, checksummed transition of
existing Mac-only mapping without altering outline or metric data.
Unlike a Microsoft symbol cmap F000 convention, this is Mac Roman
encoding conversion; unlike BdfUnicodeBerth, it operates on static
TrueType sfnt tables.

## Run

Python 3.10+ standard library only. Use only fonts for which the
operator has modification rights, and whose mapping edition is known.
No network, account, paid service, or font installation is required.

~~~sh
python3 mac_roman_cmap_berth.py normalize \
  examples/verification/case-01-source.ttf unicode.ttf receipt.json \
  --accept-apple-roman-2005
python3 mac_roman_cmap_berth.py restore unicode.ttf receipt.json original.ttf
~~~

The flag explicitly adopts Apple Mac Roman c02/Euro edition. It must
not be used to guess the semantics of an old or ambiguous font.
Unsupported or conflicting inputs HOLD (exit status 2) before semantic
candidate output. Existing paths are not overwritten. Keep the receipt
with the candidate; inspect destinations if an I/O interruption occurs
during the two separate writes.

## Exact mapping and preservation

Each nonzero format-0 byte-to-GID entry at a supported printable Mac
code maps to the single Unicode BMP scalar from the selected mapping.
GIDs are never remapped. The complete original format-0 subtable is
retained exactly, and the two new Unicode records (platform 0 encoding
3 and platform 3 encoding 1) reference a shared format-4 subtable.
Each BMP point has its own exact delta segment, plus the required
sentinel. Characters sharing a GID remain aliases.

The original cmap table bytes are retained in the receipt. OS/2
ulUnicodeRange1..4 (offset 42, length16) are synchronized using a
coverage-intersection convention for the mapped repertoire, not a
claim of support for entire Unicode blocks. OS/2 usFirst/LastCharIndex
(offset64, length4) are synchronized from the new Unicode mapping.
The previous 20 OS/2 bytes are in the receipt. Other OS/2 and all
outline, metrics, name, loca/maxp and post bytes are retained. Only
head.checkSumAdjustment changes within head. The sfnt table directory
offsets/checksums and alignment padding are rebuilt in the original
physical order, with exact final checksum. The source and candidate
SHA-256 and canonical forward reproduction verify exact restoration.

## Limited profile and HOLD

- Trusted standalone sfnt TrueType 1.0, ten exact tables:
  head/hhea/maxp/OS/2/hmtx/cmap/loca/glyf/name/post; no signatures,
  variations, color/bitmap outlines, collections, CFF or additional
  tables. File ≤2,000,000 bytes.
- Correct sorted unique directory, contiguous 4-byte table alignments,
  zero padding; valid table checksums and whole-font checksum.
- 2–256 glyphs, ordinary static unhinted simple outlines (empty
  allowed; composite and instructions HOLD), correct bounded loca/
  horizontal metrics extents; post format 3; full OS/2 v0–5 layout.
  Nonzero embedding restriction flags outside scope. This check is not
  a copyright determination; operator rights still matter.
- Exactly one cmap, Macintosh Roman platform1 encoding0, format0
  length262, language0. Any existing other cmap record, even known
  Unicode, HOLD. All nonzero GIDs must be within glyph count.
- Supported printable Mac codes 0x20–0x7E and 0x80–0xFF except 0xF0.
  Nonzero control codes, private Apple-logo mapping (0xF0), ambiguity,
  unmapped repertoire, incompatible code/GID, older/other Roman variant
  authority or conflict HOLD.
- Unsupported fonts are rejected by the conservative parser. It is
  not a general font sanitizer, layout-engine validator, or security
  guarantee. No font is installed by the tool.

## Verification

Independent GNU iconv codebook comparison plus the documented Apple
C6 exception, independent fontTools-generated fonts and parsed tables:
- 1,224 synthetic fonts, all 222 supported Mac codes, 10,527 Unicode
  mappings, 3,878 additional alias assignments; 2,448 Unicode records.
- 320,688 original Mac subtable bytes and 806,576 other table bytes
  (excluding cmap/head/OS/2) preserved. OS/2 coverage flags and
  first/last index checked with independent fontTools logic.
- 1,545,764 original bytes restored exactly; 29 unsupported-input and
  9 receipt/candidate HOLD tests, in process only.

Actual FreeType 2.13.3, Pillow 13.0.0 and Fontconfig 2.15.0 read
24 normal candidate/reference pairs each (144 reader/font loads).
FreeType selected Unicode and Apple Roman charmaps explicitly,
confirming 604 Unicode and 604 Mac glyph indices. Pillow rasterized
1,812 masks at 16, 32 and 48 pixels, 710,186 mask pixel values;
all mask bytes, glyph bbox and advance matched the independently
generated Unicode reference. Fontconfig Unicode coverage matched
604 codepoint instances. No old Mac-only source was re-fed to those
native routes after preflight; rejected fonts were not natively read.

Optional local test dependencies: fontTools, GNU iconv, Pillow, Linux
FreeType shared library, Fontconfig fc-query. The core uses only
standard Python.

~~~sh
sh tests/verify_release.sh replay
~~~

No external or real typefaces, Apple-logo glyphs, copyrighted contours,
audio, personal information or user font installations in the fixtures.
See primary sources and measured limits（配布ZIP内: docs/evidence.md）. MIT.
