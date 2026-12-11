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

## Design choices (from the mini guide)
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

## Interview questions

**1. What is the importance of data visualization?**
It turns tables of numbers into patterns people grasp in seconds: trends, outliers, comparisons. It speeds up decisions, helps non-technical audiences, and exposes problems that summary statistics hide (for example, the discount losses here).

**2. When do you use a pie chart vs a bar chart?**
Use a pie only for a few (2–4) parts of a whole that add to 100% and where rough proportions are enough. Use a bar chart for comparing categories, ranking, many categories or small differences, because length is easier to compare than angle. I chose bars throughout this report.

**3. How do you make visualizations more engaging?**
Lead with a headline that states the insight, use colour sparingly to guide the eye, annotate the key point, keep a clear narrative, and add interactivity (filters, drill-downs, tooltips) in dashboards.

**4. What is data storytelling?**
Combining data, visuals and narrative to move an audience from context, to insight, to action. The structure here is: growth, timing, weak spot, root cause, hot spot, then recommendations.

**5. How do you avoid misleading visualizations?**
Start bar charts at zero, keep axes and scales consistent, don't truncate or distort, avoid 3D and unnecessary dual axes, label units and sources, don't cherry-pick time ranges, and use colour with consistent meaning.

**6. What are best practices in dashboard design?**
Know the audience and the question; put the most important KPIs top-left; limit to a handful of focused visuals; use consistent colours, fonts and alignment; reduce clutter; give context (targets, comparisons); add filters sparingly; and make sure it loads fast and reads on the target screen.

**7. What tools have you used for visualization?**
Fill in with your own experience. For this task I used Python (pandas, matplotlib). Tableau and Power BI are the standard BI tools named in the brief.
