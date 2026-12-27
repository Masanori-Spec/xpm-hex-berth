# XpmHexBerth

[配布ZIPをダウンロード](./XpmHexBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

**Reversible, exact X11 legacy hexadecimal palette normalization for a limited static XPM3 profile.**

日本語 README（配布ZIP内: README.ja.md） · Verification and sources（配布ZIP内: docs/verification.md） · [MIT](LICENSE)

XPM color values may use X11's legacy hexadecimal RGB notation. The Xlib legacy # syntax defines fewer than sixteen bits as high-order component bits; it is *not* CSS nibble replication and differs from Xlib's scaled rgb: syntax. Different readers can interpret the same icon differently. This tool explicitly uses the **legacy Xlib high-bit convention**, only when the 16-bit specified RGB words can be represented exactly by putting their high bytes into #RRGGBB (all low bytes zero). It edits color tokens only, retains every pixel symbol, palette identity/order, transparency marker and non-target byte, with an inverse receipt.

Example under this policy: #abc → #a0b0c0 (the same specified 16-bit X11 words a000,b000,c000), not #aabbcc. #120034005600 → #123456. #123412345678 is not exactly representable and is HOLD. Already-six-digit tokens are retained as written. If your file intentionally follows CSS-style color replication or a particular application's alternative convention, do not use this conversion. This is an explicit encoding policy, not a colorimetric transform or an inference of author intent.

In a normal synthetic preflight, Pillow interpreted #120034005600 as RGB (0,86,0), Qt as (18,52,86), and ImageMagick as (17,51,85). For #abc, Pillow yielded (0,10,188), Qt/IM (170,187,204). The normalized candidate gave (18,52,86) and (160,176,192) in all three. We do not claim the original must look identical in every color convention, device or reader.

## Quick start

Python 3.10+ standard library only, offline.

~~~sh
python3 xpm_hex_berth.py inspect examples/native/twelve-cpp1/source.xpmdata
python3 xpm_hex_berth.py normalize examples/native/twelve-cpp1/source.xpmdata result.xpm receipt.json
python3 xpm_hex_berth.py restore result.xpm receipt.json original.xpmdata
~~~

Inspect is read-only. Normalize writes fresh output/receipt. Restore checks identities, inverse patches and canonical replay before writing a fresh original. Exit 0: READY/UNCHANGED/RESTORED; exit 2: HOLD. Overwrite, overlapping paths and wrong receipt are refused. The receipt is not authentication. Examples name original and restored archives .xpmdata; use the normalized .xpm for app imports.

## Deliberately narrow profile

- Static ASCII XPM3 C array, one declaration, literal strings on separate lines, LF/CRLF. Header four integers with optional two valid hotspot coordinates; optional simple comments/blank lines before data and after array. No execution, preprocessing, string escape sequences, extensions or arbitrary C.
- Exactly one c color key per entry: legacy # with 3/6/9/12 hex digits, or one optional None entry. No named colors, rgb:, symbolic colors, grayscale/mono alternatives or transparency inference.
- 1–256 palette entries; 1–3 printable literal characters/pixel; unique symbols; all raster rows complete and every symbol known. Pixel-code array and duplicate/unused palette entries are retained. 1,000,000 pixels and 4.2 MB input caps.
- A hexadecimal entry is accepted only if every specified X11 16-bit component has zero low eight bits. No rounding or precision reduction. All exact color words and hotspot/tag text are preserved; only non-six-digit c tokens change.

HOLD: color naming or visual-key ambiguity, unrepresentable components, unsupported syntax, duplicate/missing symbols or multiple transparency markers, unknown data, cpp >3. A normal cpp4 candidate was explicitly rejected by the installed ImageMagick during preliminary native verification; cpp4 has been conservatively excluded from the common tested compatibility profile, not declared invalid XPM. No repeated test of that refused input.

## Measured verification (all synthetic)

| Check | Result |
|---|---:|
| Independent palette and raster model | 1,200 cases (960 changed / 240 unchanged) |
| Palette entries / changed tokens | 28,743 / 17,198 |
| Pixels / encoded symbol bytes unchanged | 176,005 / 352,136 |
| Original bytes restored | 1,027,025 |
| Entire single-component space (four widths) | 69,904 checks |
| Exactly representable / precision HOLD | 784 / 69,120 |
| Input / receipt HOLD | 35 / 16 |
| Actual CLI | 17 checks |
| Actual native reader loads | 162 |
| Native RGBA mismatching pixels | 0 |

Formal native suite: 18 normal synthetic cases × 3 variants (candidate, independently constructed six-digit XPM, literal RGBA PNG) × 3 readers: Pillow 13.0.0, ImageMagick 7.1.1-43 Q16, Qt5.15.15. 1,433 pixels per variant per reader, 12,897 measured pixel instances, exact selected RGBA codes including transparent entries. Source/restored .xpmdata and parser HOLD inputs are not passed to the formal native suite. Hotspot values are preserved and independently checked as bytes/metadata, not a claim about cursor placement support. No external palette, images or personal content.

Existing XPM readers and direct color edits offer useful alternative workflows. The distinction here is a strict explicit legacy encoding choice, exact representability certificate for every accepted component, no palette/pixel rewriting, and byte-identical inverse. No world-first claim.

~~~sh
python3 -B tests/test_oracle.py oracle-new
python3 -B tests/test_cli.py cli-new
# Optional installed reader verification:
python3 -B tests/test_native.py native-new
QT_QPA_PLATFORM=offscreen /usr/bin/python3 -B tests/test_qt.py native-new qt-new
sh tests/verify_release.sh replay-new
~~~

Use fresh output directories. Native third-party tools remain under their own licenses and are not bundled.
