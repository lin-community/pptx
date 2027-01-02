# pptx

[English](README.md) | 简体中文

纯 Lin 实现的 OOXML `.pptx` (PresentationML) 演示文稿构建与读取库，复用 `zip`、`xml`、`image`、`chart` 与 `bytes`，零重复 ZIP/XML 解析器。

## 依赖

- `lin-community/zip` (`^0.1.5`，锁定 `0.1.7`) — 带零拷贝 `ReadStoredSlice`、Zip Slip 与压缩炸弹防护的 ZIP 读写
- `lin-community/xml` (`^0.1.5`，锁定 `0.1.6`) — 严格转义 `XmlWriter`、零 DOM `XmlSliceReader` 与禁用 DTD/ENTITY 的有界 `ParseSliceWith`
- `lin-community/image` (`^0.2.4`，锁定 `0.2.8`) — PNG 校验解码与 RGBA8 编码
- `lin-community/chart` (`^0.2.1`，锁定 `0.2.4`) — 矢量 SVG 与光栅 PNG 图表嵌入
- `lin-community/bytes` (`^0.3.6`，锁定 `0.3.10`) — PNG 头签名/大端读取与 UTF-8 字节转换

## 安装

```toml
[dependencies]
"lin-community/pptx" = "0.1.4"
```

需要 Lin `>=0.22.0`。

## 功能特性

- 支持 `16:9` 与 `4:3` 演示文稿，包含幻灯片母版与版式部件
- 定位文本框及富文本样式（粗体、斜体、下划线、十六进制颜色、字号、字体）
- 形状（`rect`、`roundRect`、`ellipse`）、表格（`<a:tbl>`）与幻灯片背景色
- 嵌入 PNG 图片与 SVG/PNG 图表（`ppt/media/` + `<p:pic>`）
- 演讲者备注（`ppt/notesSlides/`）与 Dublin Core 元数据（`docProps/core.xml`）
- 完整往返读写 `ToBytes()` / `ParsePptx()` / `ParsePptxWithLimits()`
- 内置 fail-closed OOXML 安全防护：拒绝 Zip Slip（`..`）、符号链接 ZIP 条目、重复 ZIP 条目、外部关系目标（`TargetMode="External"`）、压缩/放大炸弹、XML 深度/属性/字节炸弹与 XXE/DTD/实体扩展

## 基准测试

在 Apple Silicon（`aarch64-macos`，`Lin 0.22.0`，`lin bench --opt speed --time 100ms --samples 3`，`0 unsafe`，`pure: true`）上实测：

| 基准项 | `v0.1.3`（`pre_opt`） | `v0.1.4` | 变化 | 内存 / 分配次数 |
| --- | --- | --- | --- | --- |
| `BenchPptxBuildAndParse5Slides` | `953.0 us`（`529.8 KB`，`1,174 allocs`） | **`429.3 us`** | **`-55.0%`**（**2.22×**） | **`140.3 KB`，`581 allocs`**（内存减少 `3.78×`，分配减少 `2.02×`） |
| `BenchPptxWriteOnly5Slides` | — | **`95.1 us`** | — | **`84.9 KB`，`62 allocs`** |
| `BenchPptxParseOnly5Slides` | — | **`330.1 us`** | — | **`54.7 KB`，`512 allocs`** |

## 许可证

Apache-2.0 — 见 [LICENSE](LICENSE)。
