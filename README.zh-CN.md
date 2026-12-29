# pptx

[English](README.md) | 简体中文

纯 Lin 实现的 OOXML `.pptx` (PresentationML) 演示文稿构建与读取库，复用 `zip`、`xml`、`image`、`chart` 与 `bytes`，零重复 ZIP/XML 解析器。

## 依赖

- `lin-community/zip` (`^0.1.5`) — 带 Zip Slip 与压缩炸弹防护的 ZIP 读写
- `lin-community/xml` (`^0.1.5`) — 严格转义 `XmlWriter` 与禁用 DTD/ENTITY 的有界 `ParseSliceWith`
- `lin-community/image` (`^0.2.4`) — PNG 校验解码与 RGBA8 编码
- `lin-community/chart` (`^0.2.1`) — 矢量 SVG 与光栅 PNG 图表嵌入
- `lin-community/bytes` (`^0.3.6`) — PNG 头签名/大端读取与 UTF-8 字节转换

## 安装

```toml
[dependencies]
"lin-community/pptx" = "0.1.0"
```

需要 Lin `>=0.22.0`。

## 功能特性

- 支持 `16:9` 与 `4:3` 演示文稿，包含幻灯片母版与版式部件
- 定位文本框及富文本样式（粗体、斜体、下划线、十六进制颜色、字号、字体）
- 形状（`rect`、`roundRect`、`ellipse`）、表格（`<a:tbl>`）与幻灯片背景色
- 嵌入 PNG 图片与 SVG/PNG 图表（`ppt/media/` + `<p:pic>`）
- 演讲者备注（`ppt/notesSlides/`）与 Dublin Core 元数据（`docProps/core.xml`）
- 完整往返读写 `ToBytes()` / `ParsePptx()` / `ParsePptxWithLimits()`
- 内置 Zip Slip（`..`）、压缩炸弹、XML 深度炸弹与 XXE/DTD 防护

## 基准测试

在 Apple Silicon（`aarch64-macos`，`Lin 0.22.0-rc.1`，`lin bench . --opt speed --samples 5 --time 200ms`，`0 unsafe`，`pure: true`）上实测：

| 基准项 | `v0.1.1` | `v0.1.2` | 加速比 | 内存 / 分配次数 |
| --- | --- | --- | --- | --- |
| `BenchPptxBuildAndParse5Slides` | `3.4 ms`（`1.6 MB`，`4,594 allocs`） | **`843.1 us`** | **4.03×** | **`532.5 KB`，`1,175 allocs`**（分配减少 `3.91×`） |

## 许可证

Apache-2.0 — 见 [LICENSE](LICENSE)。
