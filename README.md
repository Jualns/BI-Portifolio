# BI Portfolio

Power BI projects built on public datasets, from raw data to a finished report: data modeling (star schema, DAX measures), layout design and storytelling.

All reports are stored as `.pbix` files or as Power BI Projects (`.pbip` / TMDL), so the model and the report definition can be read as plain text in this repository.

## Projects

| # | Project | Data source | Format |
|---|---------|-------------|--------|
| 0 | **Layout** | Shared design assets (backgrounds, icons, `Layouts V1.pptx`) reused across the reports | assets |
| 1 | **Food** (`Nutrição`) | PH Food Brazil (nutrition codebook and food table) | `.pbix` |
| 2 | **Macroeconomic USA 1993-2025** | Kaggle: *USA macroeconomic rate of changes* | data only |
| 3 | **Commodity Price History** | Kaggle: *Commodity futures price history* (24 commodities) | data only |
| 4 | **ESG & Financial Performance** | Company ESG and financial dataset | `.pbip` (TMDL) |
| 5 | **Hard-to-fill occupations catalog, Spain** | Catalog of hard-to-fill occupations | data only (work in progress) |
| 6 | **USA House Sales** | Kaggle: *US house sales data* | layout and data |
| 7 | **Personal Health** | Personal weight and nutrition tracking, DAX measures such as day-over-day average weight | `.pbip` (TMDL) |

Folders marked "data only" hold the dataset and layout material, not yet a finished report.

## Tools

- Power BI Desktop (PBIP/TMDL project format)
- DAX and Power Query (M)
- Dimensional modeling (fact and dimension tables)
- PowerPoint layouts exported as SVG/PNG report backgrounds

## Notes

- Datasets come from public sources (links in the folders). Check each source for its own license.
- In `7. Personal Health` the URL of the published Google Sheet was removed. To open that model, point the `FAT_Peso` and parameter queries to your own CSV source.
- Licensed under GPL-3.0 (see `LICENSE`).
