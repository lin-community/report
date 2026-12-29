# report

Pure-Lin declarative BI report engine combining `dataframe`, `decimal`, `chart`, `barcode`, `icons`, `xlsx`, `pdf-gen`, and `table`.

## Features

- Declarative `ReportDocument` with `PageHeader`, `GroupHeader`, `Detail`, `GroupFooter`, `PageFooter`, watermark, and dynamic `Page N of M` pagination.
- Exact `decimal`-backed aggregations: `Sum`, `Avg`, `Min`, `Max`, `Count` (per-group and grand total).
- Direct `ReportDocument.FromDataFrame` ingestion from `dataframe.DataFrame`.
- Embedded `chart.ChartSpec`, `barcode` Code128, and `icons` vector icons.
- `pub trait ReportRenderer` with 4 production renderers:
  - `XlsxReportRenderer` (`xlsx.StreamWriter` real `.xlsx` workbook)
  - `PdfReportRenderer` (`pdf-gen` real multi-page PDF)
  - `HtmlReportRenderer` (XSS-escaped HTML + inline SVG chart/icons/barcode + watermark)
  - `TableReportRenderer` (aligned Unicode/Markdown terminal report via `table`)

## License

Apache-2.0 — see [LICENSE](LICENSE).
