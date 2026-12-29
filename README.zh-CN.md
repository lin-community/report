# report

[English](README.md) | 简体中文

纯 Lin 声明式 BI 报表引擎（`v0.1.2`，`Lin >= 0.22.0-rc.1`）：串联 `dataframe`、`decimal`、`chart`、`barcode`、`icons`、`xlsx`、`pdf-gen` 与 `table`。

## 核心特性

- **声明式分区与动态分页**：`ReportDocument` 支持 `PageHeader`、`GroupHeader`、`Detail`、`GroupFooter`、`PageFooter`、水印，以及基于 `BandSpec` 与 `FormatPageToken` 的 `Page {page} of {pages}` 动态分页。
- **精确 `decimal` 聚合**：基于 `lin-community/decimal` 提供分组小计与总计的 `Sum`、`Avg`、`Min`、`Max`、`Count`（`AggOp`）。
- **直接接入 DataFrame**：可通过 `ReportDocument.FromDataFrame` 从 `dataframe.DataFrame` 构建报表。
- **内置可视化元素**：支持嵌入 `chart.ChartSpec` 图表、Code128 条形码（`RenderBarcodeSvg`，基于 `lin-community/barcode`）与矢量图标（`lin-community/icons`）。
- **4 大真实 `ReportRenderer` 渲染器**：
  - `XlsxReportRenderer`：基于 `xlsx.StreamWriter` 生成真实 `.xlsx` 工作簿。
  - `PdfReportRenderer`：基于 `pdf-gen` 生成多页 PDF（默认使用 Standard-14 `Helvetica`，可通过 `NewWithFont` 嵌入自定义/CJK TrueType 字体）。
  - `HtmlReportRenderer`：生成 XSS 转义后的 HTML，内联 SVG 图表、图标、条形码与水印。
  - `TableReportRenderer`：基于 `lin-community/table` 生成对齐终端表格。

## 安装

在 `lin.toml` 中添加依赖（要求 `lin = ">=0.22.0"`）：

```toml
[dependencies]
"lin-community/report" = ">=0.1.0"
```

## 快速上手

```lin
import dataframe
import report

let cols: List[dataframe.Series] = [
	dataframe.Series.FromUtf8("Region", ["East", "East", "West"]),
	dataframe.Series.FromFloat64("Amount", [100.25, 200.75, 149.0]),
]
let df = try dataframe.DataFrame.New(cols)
var doc = try report.ReportDocument.FromDataFrame("Q4 Sales Report", df)
doc.watermark = "CONFIDENTIAL"
doc.groupByCol = 0
doc.aggSpecs = [
	report.AggColumn{ columnIndex: 1; label: "Amount"; op: .Sum },
	report.AggColumn{ columnIndex: 1; label: "Rows"; op: .Count },
]

let html = try report.HtmlReportRenderer.New().Render(doc)
let xlsxFile = try report.XlsxReportRenderer.New().Render(doc)
let pdfFile = try report.PdfReportRenderer.New().Render(doc)
let textTable = try report.TableReportRenderer.New().Render(doc)
```

## 基准测试

在 `Lin 0.22.0-rc.1`（`aarch64-macos`，`lin bench --opt speed --samples 5 --time 200ms`）上实测：

| 基准项 | `0.1.1` 基线 | `0.1.2` 优化后 | 加速比 | 内存 / 分配次数（`0.1.1` -> `0.1.2`） |
| --- | --- | --- | --- | --- |
| `BenchReportHtmlRender` | `223.6 us` | `95.6 us` | **2.34×** | `92.9 KB / 1,060a` -> `39.0 KB / 155a` |
| `BenchReportXlsxRender` | `535.9 us` | `362.7 us` | **1.48×** | `346.9 KB / 920a` -> `272.5 KB / 461a` |

## 跨目标支持与说明

- 已通过 `native`、`x86_64-linux`、`x86_64-windows`（含 `--include-tests`）以及 `wasm32-wasi`、`js-none` 零警告检查。
- `PdfReportRenderer.New()` 默认使用 Standard-14 `Helvetica`（仅覆盖 ASCII/Latin-1 字符）；渲染中文或自定义字体时请通过 `PdfReportRenderer.NewWithFont(fontName, fontBytes)` 传入 TrueType 字体字节。
- 依赖：`xlsx`（`>=0.1.3`）、`pdf-gen`（`>=0.1.3`）、`chart`（`>=0.2.1`）、`barcode`（`>=0.1.1`）、`icons`（`>=0.1.0`）、`dataframe`（`>=0.2.6`）、`table`（`>=0.1.7`）、`decimal`（`>=0.2.1`）。

## 验证

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --target x86_64-linux --deny-warnings .
lin check --target wasm32-wasi --deny-warnings .
lin check --target js-none --deny-warnings .
lin test --no-cache .
```

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
