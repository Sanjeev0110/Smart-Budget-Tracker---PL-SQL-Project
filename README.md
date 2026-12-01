# Smart Budget Tracker: PL/SQL Data & Risk Analytics Project

A PL/SQL-based expense tracking system for individuals and groups, extended with a **data analytics and financial risk layer**. It goes beyond recording expenses: it measures spending behaviour, flags budget and debt risk, and presents the results in an interactive dashboard.

**Tech stack:** Oracle SQL, PL/SQL (procedures, functions, packages, triggers), window functions, CTEs, HTML/JavaScript (Chart.js) dashboard.

---

## 1. Business Problem

Individuals and shared groups (roommates, trips, families) often cannot answer basic financial questions:

- Where is the money actually going, and is it changing month to month?
- Which categories regularly exceed budget?
- Who owes whom, and how exposed is each person to unpaid debt?
- Is spending concentrated in a few categories or in a few unusual transactions?

This project answers those questions with SQL-driven metrics and a risk score per user.

---

## 2. Data Model

```mermaid
erDiagram
    USERS ||--o{ EXPENSES : makes
    GROUPS ||--o{ EXPENSES : contains
    USERS ||--o{ GROUP_MEMBERS : joins
    GROUPS ||--o{ GROUP_MEMBERS : has
    USERS ||--o{ DEBTS : owes
    USERS ||--o{ BUDGETS : sets
```

| Table | Purpose |
|---|---|
| `Users` | User master data |
| `Groups` / `Group_Members` | Group definitions and membership |
| `Expenses` | Fact table: amount, category, description, expense date, user, group |
| `Debts` | Who owes whom after expense splitting |
| `Budgets` *(analytics extension)* | Monthly limit per user per category |

> Column names in the SQL below follow the usual naming (`user_id`, `group_id`, `amount`, `category`, `expense_date`). Adjust them if your schema differs.

---

## 3. Core Features (Transaction Layer)

**Expense management:** `Add_Expense`, `Edit_Expense`, `Delete_Expense` (with error handling for missing records and insufficient permissions), `View_Expenses_By_Group`, `View_Expenses_By_User`.

**Expense splitting:** `Split_Expense_Equally`, `Split_Expense_Custom`, `Calculate_Total_Owed`.

**Reporting:** `Generate_User_Report`, `Generate_Group_Report`, `View_Balance_Sheet`, `User_Monthly_Spending_Report`, `User_Debt_Report`, `Category_Wise_Spending`, `Group_Wise_Spending`, `Saving_Recommendation`.

---

## 4. Analytics Layer

### 4.1 KPI Definitions

| KPI | Definition |
|---|---|
| Total spend | Sum of expenses in the period |
| Savings rate | (Income − Expense) / Income |
| Budget utilisation | Actual spend / Budgeted spend |
| Budget variance % | (Actual − Budget) / Budget × 100 |
| MoM change % | (This month − Last month) / Last month × 100 |
| Category share % | Category spend / Total spend × 100 |
| Net debt position | Amount others owe the user − Amount the user owes |

### 4.2 Sample Analytical Queries

**Month-over-month spending trend (window function)**
```sql
WITH monthly AS (
    SELECT TRUNC(expense_date, 'MM') AS month_start,
           SUM(amount)               AS total_spend
    FROM   expenses
    WHERE  user_id = :user_id
    GROUP  BY TRUNC(expense_date, 'MM')
)
SELECT month_start,
       total_spend,
       LAG(total_spend) OVER (ORDER BY month_start) AS prev_month,
       ROUND((total_spend - LAG(total_spend) OVER (ORDER BY month_start))
             / NULLIF(LAG(total_spend) OVER (ORDER BY month_start), 0) * 100, 1) AS mom_pct,
       ROUND(AVG(total_spend) OVER (ORDER BY month_start
             ROWS BETWEEN 2 PRECEDING AND CURRENT ROW), 2) AS moving_avg_3m
FROM   monthly
ORDER  BY month_start;
```

**Budget vs actual with variance**
```sql
SELECT b.category,
       b.monthly_limit                                   AS budget,
       NVL(SUM(e.amount), 0)                             AS actual,
       NVL(SUM(e.amount), 0) - b.monthly_limit           AS variance,
       ROUND((NVL(SUM(e.amount), 0) - b.monthly_limit)
             / b.monthly_limit * 100, 1)                 AS variance_pct
FROM   budgets b
LEFT   JOIN expenses e
       ON  e.user_id  = b.user_id
       AND e.category = b.category
       AND TRUNC(e.expense_date, 'MM') = TRUNC(:month_date, 'MM')
WHERE  b.user_id = :user_id
GROUP  BY b.category, b.monthly_limit
ORDER  BY variance_pct DESC;
```

**Category share ranking (Pareto view)**
```sql
SELECT category,
       SUM(amount)                                              AS total,
       ROUND(RATIO_TO_REPORT(SUM(amount)) OVER () * 100, 1)     AS share_pct,
       ROUND(SUM(SUM(amount)) OVER (ORDER BY SUM(amount) DESC)
             / SUM(SUM(amount)) OVER () * 100, 1)               AS cumulative_pct
FROM   expenses
WHERE  user_id = :user_id
GROUP  BY category
ORDER  BY total DESC;
```

---

## 5. Risk Analytics Layer

Each user receives a risk profile built from four measurable indicators.

| Risk indicator | What it measures | How it is computed |
|---|---|---|
| **Budget overrun risk** | How often and how far the user exceeds category budgets | Count of over-budget categories and average variance % |
| **Spending volatility** | Instability of monthly spend | Coefficient of variation = `STDDEV(monthly_spend) / AVG(monthly_spend)` |
| **Concentration risk** | Dependence on a few categories | Herfindahl-Hirschman Index (HHI) of category shares |
| **Debt exposure** | Net unpaid obligations to group members | Total owed ÷ (Total owed + Total receivable) |

### 5.1 Outlier / Anomaly Detection (z-score)
Flags transactions that are unusually large compared with the user's own history in the same category.
```sql
WITH stats AS (
    SELECT user_id, category,
           AVG(amount) AS mean_amt,
           STDDEV(amount) AS sd_amt
    FROM   expenses
    GROUP  BY user_id, category
)
SELECT e.expense_id, e.user_id, e.category, e.amount, e.expense_date,
       ROUND((e.amount - s.mean_amt) / NULLIF(s.sd_amt, 0), 2) AS z_score
FROM   expenses e
JOIN   stats s ON s.user_id = e.user_id AND s.category = e.category
WHERE  (e.amount - s.mean_amt) / NULLIF(s.sd_amt, 0) > 2
ORDER  BY z_score DESC;
```

### 5.2 Concentration Risk (HHI)
```sql
WITH cat AS (
    SELECT category, SUM(amount) AS amt
    FROM   expenses
    WHERE  user_id = :user_id
    GROUP  BY category
), tot AS (SELECT SUM(amt) AS total FROM cat)
SELECT ROUND(SUM(POWER(cat.amt / tot.total, 2)) * 10000) AS hhi
FROM   cat, tot;
```
Interpretation: below 1,500 is diversified, 1,500 to 2,500 is moderate, above 2,500 is concentrated.

### 5.3 Spending Volatility
```sql
WITH monthly AS (
    SELECT TRUNC(expense_date, 'MM') AS m, SUM(amount) AS spend
    FROM   expenses
    WHERE  user_id = :user_id
    GROUP  BY TRUNC(expense_date, 'MM')
)
SELECT ROUND(STDDEV(spend) / AVG(spend), 2) AS coeff_of_variation
FROM   monthly;
```

### 5.4 Composite Risk Score and Rating
Each indicator is scored 0 to 100 and combined with weights.

| Component | Weight |
|---|---|
| Budget overrun | 35% |
| Debt exposure | 25% |
| Volatility | 20% |
| Concentration | 20% |

| Score | Rating | Suggested action |
|---|---|---|
| 0 – 33 | Low | Maintain current plan |
| 34 – 66 | Medium | Review top over-budget categories |
| 67 – 100 | High | Reduce discretionary spend and settle debts |

The weights and thresholds are assumptions and can be tuned in a PL/SQL package (`risk_pkg`) to match your own policy.

### 5.5 Automated Alerts (Trigger)
A trigger or scheduled job can log an alert when a category reaches **80%** and **100%** of its monthly budget into an `alerts` table, so risk is flagged at the time the expense is added instead of at month end.

---

## 6. Dashboard

An interactive dashboard (`dashboard/budget-dashboard.html`) visualises the analytics:

- KPI cards: total income, total expense, savings rate, budget utilisation
- Monthly income vs expense trend
- Category spend split
- Budget vs actual by category
- Weekday spending pattern
- Budget variance alert list
- Month and category filters

It ships with sample data. To use real data, export your query results (CSV/JSON) from Oracle and replace the `tx` and `cats` arrays in the script. The same data model can also be loaded into Power BI or Tableau.

---

## 7. Data Quality Checks

- `NOT NULL`, `CHECK (amount > 0)` and foreign key constraints on core tables
- Duplicate detection: same user, amount, category and date
- Orphan checks: expenses referencing missing users or groups
- Debt reconciliation: the sum of debts in a group must net to zero
- Date validation: no future-dated expenses

---

## 8. Sample Insights (Illustrative)

These show the kind of findings the analysis produces; replace them with results from your own data.

1. The top three categories typically account for around 70% of total spend (Pareto effect).
2. Discretionary categories such as food delivery and entertainment tend to be heavier on weekends.
3. Months with travel or shopping spikes drive most of the overall spending volatility.
4. A small number of transactions above 2 standard deviations account for a disproportionate share of budget overruns.

---

## 9. Project Structure

```
Smart-Budget-Tracker/
├── sql/
│   ├── 01_create_tables.sql
│   ├── 02_sample_data.sql
│   ├── 03_procedures_functions.sql
│   ├── 04_analytics_queries.sql
│   ├── 05_risk_analytics.sql
│   └── 06_data_quality_checks.sql
├── dashboard/
│   └── budget-dashboard.html
└── README.md
```

---

## 10. How to Run

1. Use Oracle Database with PL/SQL support (11g or later; XE is enough).
2. Run the scripts in order: tables, sample data, procedures, analytics, risk, data quality.
3. Create initial data with `Add_New_User` and `Add_Group`, then add expenses with `Add_Expense`.
4. Run the analytics and risk queries, or call the report procedures.
5. Open `dashboard/budget-dashboard.html` in a browser.

---

## 11. Skills Demonstrated

SQL analytics (CTEs, window functions, `RATIO_TO_REPORT`, aggregation) · PL/SQL (procedures, functions, packages, triggers, exception handling) · KPI design · anomaly detection · risk scoring · data quality validation · dashboard design · data storytelling.

---

## 12. Future Improvements

- Forecast next month's spend with `REGR_SLOPE` / `REGR_INTERCEPT`
- Materialized views for monthly summaries
- Scheduled refresh with `DBMS_SCHEDULER`
- Power BI / Tableau version with a star schema and date dimension
- Larger synthetic dataset (1,000+ transactions) for more realistic analysis

---

## Conclusion

Smart Budget Tracker combines reliable expense and debt management with measurable analytics and risk indicators, so users can see not only what they spent, but how risky their financial behaviour is and what to change.
