# pptx

English | [简体中文](README.zh-CN.md)

Pure-Lin OOXML `.pptx` (PresentationML) presentation builder and reader reusing `zip`, `xml`, `image`, `chart`, and `bytes`. Zero forked ZIP or XML parsers.

## Dependencies

- `lin-community/zip` (`^0.1.5`) — ZIP archive writer/reader with Zip Slip and zip-bomb guards
- `lin-community/xml` (`^0.1.5`) — strict-escaping `XmlWriter` and bounded `ParseSliceWith` (DTD/ENTITY disabled)
- `lin-community/image` (`^0.2.4`) — PNG validation/decoding and RGBA8 encoding
- `lin-community/chart` (`^0.2.1`) — vector SVG and raster PNG chart embedding
- `lin-community/bytes` (`^0.3.6`) — PNG header signature/endian checks and UTF-8 conversion

## Installation

```toml
[dependencies]
"lin-community/pptx" = "0.1.0"
```

Requires Lin `>=0.22.0`.

## Features

- `16:9` and `4:3` presentations with slide master & slide layout parts
- Positioned text boxes with styled runs (bold, italic, underline, hex color, font size, font family)
- Shapes (`rect`, `roundRect`, `ellipse`), tables (`<a:tbl>`), and slide backgrounds
- Embedded PNG images & SVG/PNG charts (`ppt/media/` + `<p:pic>`)
- Speaker notes (`ppt/notesSlides/`) and Dublin Core metadata (`docProps/core.xml`)
- Full round-trip `ToBytes()` / `ParsePptx()` / `ParsePptxWithLimits()`
- Hard security caps against Zip Slip (`..`), compression bombs, XML depth bombs, and XXE/DTD expansion

## Benchmarks

Verified on Apple Silicon (`aarch64-macos`, `Lin 0.22.0-rc.1`, `lin bench . --opt speed --samples 5 --time 200ms`, `0 unsafe`, `pure: true`):

| Benchmark | `v0.1.1` | `v0.1.2` | Speedup | Memory / Allocs |
| --- | --- | --- | --- | --- |
| `BenchPptxBuildAndParse5Slides` | `3.4 ms` (`1.6 MB`, `4,594 allocs`) | **`843.1 us`** | **4.03×** | **`532.5 KB`, `1,175 allocs`** (`3.91×` fewer allocs) |

## License

Apache-2.0 — see [LICENSE](LICENSE).
