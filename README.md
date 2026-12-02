# Newcomers to Newfoundland and Labrador — Power BI Dashboard

An interactive Power BI dashboard analyzing new permanent residents to Newfoundland and Labrador (NL) from 2015 to 2025, with a comparison across the four Atlantic provinces.

![Dashboard overview](screenshots/dashboard-overview.png)

## Key findings

- **About 5× growth:** annual admissions to NL rose from roughly 1,100 in 2015 to 5,750 in 2024 (29,605 admissions in total over 2015–2025).
- **Economic programs lead:** about 72% of newcomers arrived through economic immigration programs.
- **Refugee admissions peaked in 2023** (1,135), then roughly halved.
- **NL held up best in Atlantic Canada:** from 2024 to 2025, admissions fell about 12% in NL, compared with 29% in New Brunswick, 36% in Nova Scotia and 44% in Prince Edward Island.

## Data source

Immigration, Refugees and Citizenship Canada (IRCC) open data on new permanent residents, published on the Government of Canada Open Government Portal.

- **Dataset:** "Permanent Residents – Monthly IRCC Updates", Canada - Permanent Residents by Province/Territory and Immigration Category
- **File used:** `EN_ODP-PR-ProvImmCat.xlsx` (https://www.ircc.canada.ca/opendata-donneesouvertes/data/EN_ODP-PR-ProvImmCat.xlsx)
- **Downloaded:** around October 8, 2026, as an Excel file, then loaded into Power BI. The dataset is updated monthly, so a newer download may have different figures.

Contains information licensed under the Open Government Licence – Canada.

## How the data was cleaned

The raw file was not analysis-ready: it had title and header rows above the table, many columns (one per year and category), and privacy-suppressed values shown as `--`. In Excel and Power Query I:

1. Removed the title and note rows at the top and promoted the real headers.
2. Kept only the rows that contain the table data.
3. Merged the category columns into one label (for example, "Economic - Total").
4. Filtered to the four main categories: Economic, Sponsored Family, Refugee & Protected Person, and All Other Immigration.
5. Kept the category column and the yearly total columns (2015–2025).
6. **Unpivoted** the year columns into a single Year / Admissions structure.
7. Replaced `--` with `0` and removed commas, because Power BI reads them as text and cannot calculate with them. This is an assumption: `--` marks a suppressed value, not a confirmed zero.
8. Extracted the year from the column names, set correct data types for every column, and renamed the columns.
9. For the Atlantic comparison table, used **Fill Up** to label each row with its province.
10. **Validated** the cleaned totals against the totals in the source file.

Result: one clean table with Category, Year and Admissions (44 rows) for NL, plus a separate table for the Atlantic comparison.

All steps are saved in Power Query, so the pipeline is refreshable: if the source file has the same name, location and layout, replace it, click **Refresh**, and every cleaning step reruns. A different file layout would need the steps adjusted.

## Dashboard features

- DAX measures (`SUM`, `FORMAT`) for totals and labels
- KPI cards for headline figures
- Line chart of admissions over time
- Stacked column charts by immigration category
- Category slicer for interactive filtering

![Atlantic comparison](screenshots/atlantic-comparison.png)

## Limitations

- IRCC suppresses small values for privacy (`--`). These cannot be counted, and I treated them as 0 so totals could be calculated, so totals for small categories may be slightly understated.
- Figures are admissions of new permanent residents. They show what changed over time, not why, and they do not show how many newcomers stayed in the province afterward.

## Repository contents

| File | Description |
|---|---|
| `NL_Newcomers_Dashboard.pbix` | Power BI report file |
| `data/` | Source data file from IRCC |
| `screenshots/` | Dashboard images |

## Tools

Power BI Desktop, Power Query, DAX, Excel
