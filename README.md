# Garment Productivity Dashboard (Power BI)

Power BI dashboard analysing whether garment production teams meet productivity targets and what drives the gaps.

## Dataset
"Productivity Prediction of Garment Employees", UCI Machine Learning Repository (public data, CC BY 4.0; credit the authors listed on the UCI page). Garment factory in Bangladesh, Jan-Mar 2015, 1,197 team-day records. https://archive.ics.uci.edu/dataset/597
This is public data, not company data.

## Business questions
1. Are teams meeting their productivity targets?
2. Which teams and department are weakest?
3. Does overtime improve productivity?
4. Do idle time and style changes explain productivity gaps?

## Data preparation (Power Query)
- Fixed the date format (month/day/year locale)
- Fixed the department typo and trimmed spaces
- Set correct data types; left blank WIP as null (no invented zeros)
- Added Target Met, Productivity Gap Row and Index columns
- Validated: row count (1,197) and average productivity checked against the source. An early error (97.4% average) was traced to a duplicate-removal step that had deleted valid rows, and fixed.

## Data model
Date table (one) related to the Garment table (many) on the date column.

## Key DAX measures
Avg Actual Productivity, Avg Target Productivity, Productivity Gap, Target Achievement %, % Days Target Met, Avg Productivity Sewing/Finishing (CALCULATE), Gap Colour.

## Key findings
1. The average hides weak teams: 73.5% actual vs 73.0% target (73.1% of team-days on target), but 6 of 12 teams miss target. Teams 7 and 6 trail by 4.6 points; Team 8 met target on only 55.0% of days.
2. In Sewing, days with a style change averaged about 62.6% vs 74.8% with none (147 of 691 days; the 2-change group has only 33 days).
3. Overtime showed no clear link to productivity. Idle time could not be assessed because almost every day had none.
Finishing beat target by 1.6 points (75.3% vs 73.7%); Sewing was on target (72.2% vs 72.4%).

## Screenshots
![Overview](screenshots/page1.png)
![Teams](screenshots/page2.png)
![Drivers](screenshots/page3.png)

## Limitations
- About 3 months of data from one factory
- WIP is blank for many rows
- Trend lines show association, not cause

## Tools
Power BI Desktop, Power Query, DAX, Excel

## Data preparation
- An excel workbook (garment_excel_summary.xlsx) reproduces the team summary with PivotTables and AVERAGEIFS; results reconcile to the dashboard.