# pptx

English | [简体中文](README.zh-CN.md)

Pure-Lin OOXML `.pptx` (PresentationML) presentation builder and reader reusing `zip`, `xml`, `image`, `chart`, and `bytes`. Zero forked ZIP or XML parsers.

## Dependencies

- `lin-community/zip` (`^0.1.5`, locked `0.1.7`) — ZIP archive writer/reader with zero-copy `ReadStoredSlice`, Zip Slip, and zip-bomb guards
- `lin-community/xml` (`^0.1.5`, locked `0.1.6`) — strict-escaping `XmlWriter`, zero-DOM `XmlSliceReader`, and bounded `ParseSliceWith` (DTD/ENTITY disabled)
- `lin-community/image` (`^0.2.4`, locked `0.2.8`) — PNG validation/decoding and RGBA8 encoding
- `lin-community/chart` (`^0.2.1`, locked `0.2.4`) — vector SVG and raster PNG chart embedding
- `lin-community/bytes` (`^0.3.6`, locked `0.3.10`) — PNG header signature/endian checks and UTF-8 conversion

## Installation

```toml
[dependencies]
"lin-community/pptx" = "0.1.4"
```

Requires Lin `>=0.22.0`.

## Features

- `16:9` and `4:3` presentations with slide master & slide layout parts
- Positioned text boxes with styled runs (bold, italic, underline, hex color, font size, font family)
- Shapes (`rect`, `roundRect`, `ellipse`), tables (`<a:tbl>`), and slide backgrounds
- Embedded PNG images & SVG/PNG charts (`ppt/media/` + `<p:pic>`)
- Speaker notes (`ppt/notesSlides/`) and Dublin Core metadata (`docProps/core.xml`)
- Full round-trip `ToBytes()` / `ParsePptx()` / `ParsePptxWithLimits()`
- Hardened fail-closed OOXML security guards against Zip Slip (`..`), symlink ZIP entries, duplicate ZIP entries, external relationship targets (`TargetMode="External"`), compression/amplification bombs, XML depth/attribute/byte bombs, and XXE/DTD/Billion-Laughs expansion

## Benchmarks

Verified on Apple Silicon (`aarch64-macos`, `Lin 0.22.0`, `lin bench --opt speed --time 100ms --samples 3`, `0 unsafe`, `pure: true`):

| Benchmark | `v0.1.3` (`pre_opt`) | `v0.1.4` | Delta | Memory / Allocs |
| --- | --- | --- | --- | --- |
| `BenchPptxBuildAndParse5Slides` | `953.0 us` (`529.8 KB`, `1,174 allocs`) | **`429.3 us`** | **`-55.0%`** (**2.22×**) | **`140.3 KB`, `581 allocs`** (`3.78×` less RAM, `2.02×` fewer allocs) |
| `BenchPptxWriteOnly5Slides` | — | **`95.1 us`** | — | **`84.9 KB`, `62 allocs`** |
| `BenchPptxParseOnly5Slides` | — | **`330.1 us`** | — | **`54.7 KB`, `512 allocs`** |

## License

Apache-2.0 — see [LICENSE](LICENSE).
