# report

English | [简体中文](README.zh-CN.md)

Pure-Lin declarative BI report engine (`v0.1.2`, `Lin >= 0.22.0-rc.1`) uniting `dataframe`, `decimal`, `chart`, `barcode`, `icons`, `xlsx`, `pdf-gen`, and `table`.

## Features

- **Declarative Bands & Pagination**: `ReportDocument` supports `PageHeader`, `GroupHeader`, `Detail`, `GroupFooter`, `PageFooter`, watermarks, and dynamic `Page {page} of {pages}` pagination via `BandSpec` and `FormatPageToken`.
- **Exact `decimal` Aggregations**: Per-group and grand-total `Sum`, `Avg`, `Min`, `Max`, and `Count` (`AggOp`) backed by `lin-community/decimal`.
- **DataFrame Ingestion**: Construct documents directly via `ReportDocument.FromDataFrame`.
- **Embedded Visuals**: Supports `chart.ChartSpec`, Code128 barcodes (`RenderBarcodeSvg` via `lin-community/barcode`), and vector icons (`lin-community/icons`).
- **4 Real `ReportRenderer` Implementations**:
  - `XlsxReportRenderer`: Produces real `.xlsx` workbooks via `xlsx.StreamWriter`.
  - `PdfReportRenderer`: Produces multi-page PDFs via `pdf-gen` (defaults to Standard-14 `Helvetica`; use `NewWithFont` to embed custom/CJK TrueType fonts).
  - `HtmlReportRenderer`: Produces XSS-escaped HTML with inline SVG chart, icons, barcode, and watermark.
  - `TableReportRenderer`: Produces aligned terminal reports via `lin-community/table`.

## Installation

Add `report` to your `lin.toml` (requires `lin = ">=0.22.0"`):

```toml
[dependencies]
"lin-community/report" = ">=0.1.0"
```

## Quick Start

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

## Benchmarks

Verified on `Lin 0.22.0-rc.1` (`aarch64-macos`, `lin bench --opt speed --samples 5 --time 200ms`):

| Benchmark | `0.1.1` Baseline | `0.1.2` Optimized | Speedup | Memory / Allocs (`0.1.1` -> `0.1.2`) |
| --- | --- | --- | --- | --- |
| `BenchReportHtmlRender` | `223.6 us` | `95.6 us` | **2.34×** | `92.9 KB / 1,060a` -> `39.0 KB / 155a` |
| `BenchReportXlsxRender` | `535.9 us` | `362.7 us` | **1.48×** | `346.9 KB / 920a` -> `272.5 KB / 461a` |

## Cross-Target Support & Scope

- Checked with zero warnings on `native`, `x86_64-linux`, `x86_64-windows` (`--include-tests`), plus `wasm32-wasi` and `js-none`.
- `PdfReportRenderer.New()` uses Standard-14 `Helvetica`, which covers ASCII/Latin-1 text; for CJK or custom typography pass TrueType font bytes to `PdfReportRenderer.NewWithFont(fontName, fontBytes)`.
- Dependencies: `xlsx` (`>=0.1.3`), `pdf-gen` (`>=0.1.3`), `chart` (`>=0.2.1`), `barcode` (`>=0.1.1`), `icons` (`>=0.1.0`), `dataframe` (`>=0.2.6`), `table` (`>=0.1.7`), `decimal` (`>=0.2.1`).

## Verification

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --target x86_64-linux --deny-warnings .
lin check --target wasm32-wasi --deny-warnings .
lin check --target js-none --deny-warnings .
lin test --no-cache .
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
