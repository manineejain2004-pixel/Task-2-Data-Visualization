# Task 2: Data Visualization and Storytelling (Superstore)

**Deliverable:** [`Superstore_Visual_Report.pdf`](Superstore_Visual_Report.pdf), an 8-slide visual report. PNG exports of each slide are in `charts/`.

## Story in one line
Superstore's sales are up 51% since 2023, but discounts above 20% are quietly eating the profit, mostly in Furniture and the Central region.

## What I did
- **Dataset:** Sample Superstore (`data/superstore.xls`): 10,194 order lines, 2023–2026, no missing values or duplicates.
- **Tools:** Python (pandas + matplotlib) to build the report. Tableau/Power BI were not used; the same charts and layout can be rebuilt there from the same Orders sheet.
- **Approach:** each slide has an insight headline, one chart, short context text and a "So what?" takeaway, following the task's mini guide.

| # | Slide | Chart | Key insight |
|---|-------|-------|-------------|
| 1 | Title and KPIs | KPI cards | $2.33M sales, $292K profit, 12.6% margin |
| 2 | Growth | Bar + line | Sales +51% since 2023; margin plateaued near 13% |
| 3 | Seasonality | Column | Q4 is 38% of sales; September is the early start |
| 4 | Category | Bar pair | Furniture margin 2.6% vs ~17% for the others |
| 5 | Sub-category | Sorted horizontal bar | Tables, Bookcases and Supplies lose money |
| 6 | Discounts | Bar by discount band | 30%+ discounts lost $136K (about 47% of total profit) |
| 7 | Regions | Bars + state losses | Central: 24% avg discount, 7.9% margin |
| 8 | Summary | Storyboard cards | Three recommended actions |

## Design choices
1. **Right chart for the data:** bars for category comparison, a line for margin trend, a sorted bar for ranking. No pie charts.
2. **Limited colour:** grey for context, blue for the focus, red only for losses and problems.
3. **Key takeaways highlighted** in the slide title and a "So what?" box.
4. **Context on every chart:** subtitle, direct value labels, source line.
5. **Business insight first:** each slide ends with an action.
6. **Summary slide / storyboard** on slide 8.

## Run it
```bash
pip install -r requirements.txt
python build_report.py
```

## Data note
Order dates in this file run to December 2026, so 2026 is treated as a full year.

---

