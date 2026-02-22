# Personal Expense Analysis Dashboard

## Project Overview

This project presents an interactive Personal Expense Analysis Dashboard developed using Tableau Public. The objective of this analysis is to examine personal spending behavior across categories and over time, in order to support informed financial decision-making and improve budgeting awareness.

The dashboard addresses key analytical questions such as: What is the total amount spent during the selected period? What is the average monthly spending? Which expense category accounts for the largest portion of spending? How does monthly spending fluctuate across time? By answering these questions, the dashboard provides a clear overview of financial patterns and highlights areas that may require closer monitoring.

The dashboard is designed for a non-technical stakeholder who wants a simple and intuitive way to monitor financial activity.

---

## Data Source


The dataset used in this project was obtained from Kaggle and contains transaction-level expense records. The dataset includes three primary fields: Date (Hijri calendar format), Category, and Amount.

The data spans from 12/1443 to 3/1446, covering approximately 27 months of recorded expenses. Each record represents an expense transaction classified under a specific category. The dataset focuses solely on expenses and does not include income information.


---

## Methodology & Approach

The project followed a structured analytical workflow.
The analysis began with data validation and preparation. The Date field was formatted correctly to ensure proper time-series aggregation, and the Amount field was verified as a numeric measure. Monthly aggregation was handled carefully to avoid incorrect averaging across transactions.

A calculated field was created using a FIXED Level of Detail (LOD) expression to compute monthly totals:

{ FIXED DATETRUNC('month',[date]) : SUM([amount]) }

This approach ensured that each month’s total spending was calculated independently before computing the overall average monthly expense. The Average Monthly Expense KPI was then derived by applying an average measure to these monthly totals.

To identify the highest spending category, a Top 1 filter was applied based on total expense amount. Time-series analysis was implemented using a continuous monthly date axis to accurately reflect spending trends over time.

The dashboard layout was structured using containers to ensure visual balance and clarity. It includes three executive KPIs at the top (Total Expenses, Average Monthly Expense, and Highest Spending Category), followed by a horizontal bar chart for category comparison and a line chart for monthly trend analysis. Interactive filter actions allow users to select a category and dynamically update the monthly trend visualization.


---
## Dashboard Screenshot

<img width="1443" height="825" alt="dashboard" src="https://github.com/user-attachments/assets/ca9b161c-d41e-414f-8494-7fe8ce6dcfad" />

---
## UI/UX Planning (Bonus)

Before implementation, a UI/UX wireframe was created using Figma to plan layout structure and user flow.

The wireframe ensured proper visual hierarchy, clean layout structure, and intuitive placement of KPIs, filter controls, and charts.

This step demonstrates attention to user-centered design principles.

<img width="1055" height="631" alt="2026-02-22 (1)" src="https://github.com/user-attachments/assets/9d4cf6c5-132b-4e06-864e-c6071086dfbb" />


---



## Key Insights

- Total expenses during the selected period reached 61,805 SAR, with an average monthly spend of approximately 2,289 SAR over 27 months.
- The highest spending category was Restaurants, indicating a significant portion of discretionary spending on dining.
- Monthly spending fluctuates, with noticeable peaks that may reflect seasonal or event-driven expenses.
- Monitoring monthly averages helps identify irregular or high spending periods.

---

## Live Dashboard Link

Access the interactive Tableau Public dashboard here:

(https://public.tableau.com/app/profile/albandari.hamad/viz/PersonalExpenseAnalysisDashboardF/Dashboard1?publish=yes)
---

## Assumptions & Limitations

- The dataset does not include income data; therefore, net savings analysis is not included.
- Categories are assumed to be correctly classified.
- The analysis is limited to the available time range in the dataset.







