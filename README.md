# SQL Business Analysis Project

A full-stack SQL analysis of a SaaS business dataset covering revenue, customers, product usage, sales pipeline, subscriptions, and support tickets. Raw CSV data was staged, cleaned, and type-cast into normalized tables in SQL Server before analysis.

## Database Schema

| Table | Rows | Description |
|---|---|---|
| `customers` | 2,500 | Customer master with plan, segment, region, MRR, health score |
| `monthly_revenue` | 31,697 | Monthly MRR/ARR snapshots per customer |
| `product_usage` | 15,426 | Monthly feature usage, logins, API calls, errors |
| `sales_pipeline` | 3,500 | Opportunities with stage, channel, owner, and close dates |
| `subscriptions` | 34,373 | Subscription events including upgrades, downgrades, churn |
| `support_tickets` | 10,224 | Tickets with priority, category, resolution time, CSAT |

---

## ETL Pipeline

Data was loaded from CSV files into raw staging tables (all `VARCHAR`), stripped of ID prefixes (e.g. `CUST-`, `REP-`), then inserted into typed clean tables using `TRY_CAST` for safe conversion.

```sql
-- Stage → Clean example (customers)
INSERT INTO customers
SELECT
    TRY_CAST(customer_id AS INT),
    company_name, contact_name, contact_email, industry, segment, region, country,
    acquisition_channel, [plan],
    TRY_CAST(seats AS INT),
    TRY_CAST(mrr AS DECIMAL(10,2)),
    TRY_CAST(health_score AS DECIMAL(5,2)),
    TRY_CAST(signup_date AS DATETIME)
FROM raw_customers
WHERE TRY_CAST(customer_id AS INT) IS NOT NULL;
```

A reusable `customer_summary` view was created to power multiple LTV queries:

```sql
CREATE VIEW customer_summary AS
SELECT 
    customer_id,
    MIN(month) AS first_month,
    MAX(month) AS last_month,
    DATEDIFF(month, MIN(month), MAX(month)) + 1 AS lifetime_months,
    SUM(mrr) / (DATEDIFF(month, MIN(month), MAX(month)) + 1) AS avg_monthly_mrr,
    CASE WHEN MAX(month) < '2024-12-01' THEN 'Yes' ELSE 'No' END AS churned
FROM monthly_revenue
GROUP BY customer_id;
```

---

## Analysis

### Monthly Revenue Analysis

---

#### Q1 — What are the customer lifetime values?

```sql
-- Overall average LTV
SELECT AVG(avg_monthly_mrr * lifetime_months) AS avg_ltv
FROM customer_summary;

-- LTV by churn status
SELECT churned, AVG(avg_monthly_mrr * lifetime_months) AS avg_ltv
FROM customer_summary
GROUP BY churned;
```

**Overall average LTV: $21,622.69**

| churned   |   avg_ltv |
|:----------|----------:|
| No        |   24159.9 |
| Yes       |   13593.3 |

> Active customers have an LTV nearly **2× higher** than churned customers, underscoring the compounding value of retention.

---

#### Q2 — Which customers have the highest and lowest lifetime value?

```sql
-- Top 20
SELECT TOP 20
    c.customer_id, c.company_name,
    cs.avg_monthly_mrr,
    cs.avg_monthly_mrr * cs.lifetime_months AS lifetime_value,
    cs.lifetime_months, churned
FROM customer_summary cs
JOIN customers c ON cs.customer_id = c.customer_id
ORDER BY lifetime_value DESC;

-- Bottom 20 (customers active > 12 months)
SELECT TOP 20
    c.customer_id, c.company_name,
    cs.avg_monthly_mrr,
    cs.avg_monthly_mrr * cs.lifetime_months AS lifetime_value,
    cs.lifetime_months, churned
FROM customer_summary cs
JOIN customers c ON cs.customer_id = c.customer_id
WHERE lifetime_months > 12
ORDER BY lifetime_value ASC;
```

**Top 20 by Lifetime Value**

| customer_id   | company_name               |   avg_monthly_mrr |   lifetime_value |   lifetime_months | churned   |
|:--------------|:---------------------------|------------------:|-----------------:|------------------:|:----------|
| CUST-01482    | Cooper-Pearson             |           7685.94 |           315123 |                41 | No        |
| CUST-00189    | Wilson, Robbins and Ayers  |           7933.64 |           269744 |                34 | No        |
| CUST-00298    | Goodman, Franco and Carr   |           7681.48 |           268852 |                35 | No        |
| CUST-01978    | Collins LLC                |           7423.08 |           267231 |                36 | No        |
| CUST-00165    | Harris Group               |           5051.29 |           217205 |                43 | No        |
| CUST-02170    | Reid, Simon and Pratt      |           6729.71 |           215351 |                32 | No        |
| CUST-01833    | Powers, Gibbs and Yoder    |           5943.85 |           213979 |                36 | No        |
| CUST-01776    | Jefferson LLC              |           5450.56 |           207121 |                38 | No        |
| CUST-00235    | Harris-Powell              |           5596.4  |           207067 |                37 | No        |
| CUST-00292    | Randall, Blair and Hendrix |           6158.85 |           203242 |                33 | No        |
| CUST-01343    | George and Sons            |           4570.59 |           201106 |                44 | No        |
| CUST-01246    | Jordan Ltd                 |           4559.43 |           200615 |                44 | No        |
| CUST-01744    | Tate and Sons              |           6053.88 |           199778 |                33 | No        |
| CUST-02431    | Brown, Graves and Figueroa |           7084.17 |           198357 |                28 | No        |
| CUST-01851    | White and Sons             |           4487.56 |           188478 |                42 | No        |
| CUST-01831    | Harvey Group               |           4163.86 |           187374 |                45 | No        |
| CUST-01535    | Smith LLC                  |           5292.87 |           185250 |                35 | No        |
| CUST-02262    | Christensen LLC            |           6159.37 |           184781 |                30 | No        |
| CUST-01719    | Phillips LLC               |           4738.62 |           180068 |                38 | No        |
| CUST-02141    | Yang, Johnson and Dixon    |           4348.7  |           178297 |                41 | Yes       |

**Bottom 20 by Lifetime Value** *(active > 12 months)*

| customer_id   | company_name                  |   avg_monthly_mrr |   lifetime_value |   lifetime_months | churned   |
|:--------------|:------------------------------|------------------:|-----------------:|------------------:|:----------|
| CUST-01152    | Smith and Sons                |             49.91 |           648.83 |                13 | No        |
| CUST-02321    | Obrien, Farmer and Martin     |             49.22 |           689.11 |                14 | No        |
| CUST-00468    | Gutierrez, Lee and Dyer       |             54.12 |           703.5  |                13 | No        |
| CUST-01735    | Higgins and Sons              |             51    |           714.02 |                14 | Yes       |
| CUST-01186    | Washington, Lopez and Bowman  |             51.48 |           720.71 |                14 | Yes       |
| CUST-01171    | Mclaughlin-Flores             |             48.84 |           732.57 |                15 | No        |
| CUST-00691    | Coffey-Leach                  |             57.58 |           748.51 |                13 | No        |
| CUST-00820    | Owens-Holmes                  |             53.63 |           750.82 |                14 | Yes       |
| CUST-01377    | Terry, Cannon and Jones       |             59.79 |           777.3  |                13 | No        |
| CUST-00741    | Elliott, Gardner and Gonzalez |             60.48 |           786.24 |                13 | No        |
| CUST-02043    | Brown-Coleman                 |             61.5  |           799.48 |                13 | Yes       |
| CUST-00551    | Clark-Gomez                   |             52.97 |           847.55 |                16 | No        |
| CUST-00712    | Brandt-Peck                   |             62.18 |           870.5  |                14 | No        |
| CUST-01267    | Raymond, Morgan and Flores    |             68.57 |           891.39 |                13 | No        |
| CUST-00414    | Banks PLC                     |             52.96 |           900.29 |                17 | No        |
| CUST-01805    | Walter, Sanford and Butler    |             54.66 |           929.24 |                17 | Yes       |
| CUST-01224    | Gray-Morales                  |             66.64 |           933    |                14 | No        |
| CUST-02137    | Campbell, Kemp and Smith      |             58.66 |           938.53 |                16 | No        |
| CUST-01095    | Grant, Burns and Reed         |             67.18 |           940.49 |                14 | No        |
| CUST-01295    | Francis Ltd                   |             58.85 |           941.63 |                16 | No        |

---

#### Q3 — Which churned customers should be prioritized for win-back?

```sql
SELECT
    c.customer_id, c.company_name,
    cs.avg_monthly_mrr, cs.lifetime_months,
    cs.avg_monthly_mrr * cs.lifetime_months AS lifetime_value, churned
FROM customer_summary cs
JOIN customers c ON cs.customer_id = c.customer_id
WHERE cs.churned = 'Yes'
ORDER BY lifetime_value DESC;
```

**Top 20 Churned Customers by LTV**

| customer_id   | company_name                 |   avg_monthly_mrr |   lifetime_months |   lifetime_value |
|:--------------|:-----------------------------|------------------:|------------------:|-----------------:|
| CUST-02141    | Yang, Johnson and Dixon      |           4348.7  |                41 |         178297   |
| CUST-00632    | Hensley Ltd                  |           5501.13 |                31 |         170535   |
| CUST-02068    | Nguyen PLC                   |           6193.03 |                27 |         167212   |
| CUST-02366    | Smith, Vargas and Mueller    |           5763.19 |                26 |         149843   |
| CUST-00076    | Hall-Robbins                 |           5968.23 |                25 |         149206   |
| CUST-01044    | Gray, Gomez and Carroll      |           4466.7  |                33 |         147401   |
| CUST-01919    | Barton-Knapp                 |           7628.75 |                19 |         144946   |
| CUST-02122    | Smith Inc                    |           7174.57 |                20 |         143491   |
| CUST-01278    | Kelly, Francis and Hanson    |           7905.87 |                18 |         142306   |
| CUST-01425    | Farmer, Zavala and Foley     |           5123.39 |                27 |         138331   |
| CUST-01901    | Woods-Robinson               |           4269.05 |                32 |         136610   |
| CUST-01464    | Winters-Johnson              |           5473.45 |                24 |         131363   |
| CUST-01427    | Jacobs-Wright                |           6237.04 |                21 |         130978   |
| CUST-02440    | Banks, Wilson and Harris     |           4935.2  |                26 |         128315   |
| CUST-01786    | Santiago and Sons            |           6284.52 |                19 |         119406   |
| CUST-00732    | Gonzalez-Klein               |           4749.89 |                25 |         118747   |
| CUST-01258    | Bates Inc                    |           3255.62 |                35 |         113947   |
| CUST-01731    | Calhoun-Phillips             |           4990.05 |                21 |         104791   |
| CUST-01466    | Rose-Smith                   |           4801.94 |                21 |         100841   |
| CUST-01794    | Peterson, Rodriguez and Bass |           4937.05 |                18 |          88866.9 |

---

### Customer Analysis

---

#### Q4 — What is the revenue volume by segment and region? *(2023)*

```sql
SELECT c.segment, c.region, SUM(m.mrr) AS total_mrr_2023
FROM customers c
JOIN monthly_revenue m ON c.customer_id = m.customer_id
WHERE m.month >= '2023-01-01' AND m.month <= '2023-12-31'
GROUP BY c.segment, c.region
ORDER BY total_mrr_2023 DESC;
```

| segment    | region               |   total_mrr_2023 |
|:-----------|:---------------------|-----------------:|
| Enterprise | North America        |      2.41333e+06 |
| SMB        | North America        |      1.98361e+06 |
| Mid-Market | North America        |      1.86712e+06 |
| Enterprise | Europe               |      1.7494e+06  |
| SMB        | Europe               |      1.53185e+06 |
| Mid-Market | Europe               |      1.38623e+06 |
| SMB        | Asia-Pacific         | 946100           |
| Mid-Market | Asia-Pacific         | 863513           |
| Enterprise | Asia-Pacific         | 786830           |
| SMB        | Latin America        | 428703           |
| Enterprise | Latin America        | 384795           |
| Mid-Market | Latin America        | 366662           |
| Enterprise | Middle East & Africa | 312722           |
| Mid-Market | Middle East & Africa | 156361           |
| SMB        | Middle East & Africa |  57111.9         |

---

#### Q5 — What is the average MRR by segment and region? *(2023)*

```sql
SELECT c.segment, c.region, AVG(m.mrr) AS avg_mrr_2023
FROM customers c
JOIN monthly_revenue m ON c.customer_id = m.customer_id
WHERE m.month BETWEEN '2023-01-01' AND '2023-12-31'
GROUP BY c.segment, c.region
ORDER BY avg_mrr_2023 DESC;
```

| segment    | region               |   avg_mrr_2023 |
|:-----------|:---------------------|---------------:|
| Enterprise | Europe               |        3629.46 |
| Enterprise | Middle East & Africa |        3362.61 |
| Enterprise | North America        |        3278.99 |
| Enterprise | Asia-Pacific         |        3172.7  |
| Enterprise | Latin America        |        2304.16 |
| Mid-Market | Middle East & Africa |        1906.84 |
| Mid-Market | Europe               |        1893.75 |
| Mid-Market | Asia-Pacific         |        1798.99 |
| Mid-Market | Latin America        |        1779.91 |
| Mid-Market | North America        |        1733.63 |
| SMB        | Latin America        |        1001.64 |
| SMB        | Asia-Pacific         |         992.76 |
| SMB        | North America        |         942.33 |
| SMB        | Europe               |         909.11 |
| SMB        | Middle East & Africa |         307.05 |

---

#### Q6 — What is the revenue snapshot as of December 2023?

```sql
SELECT c.segment, c.region, SUM(m.mrr) AS dec_2023_mrr
FROM customers c
JOIN monthly_revenue m ON c.customer_id = m.customer_id
WHERE m.month = '2023-12-01'
GROUP BY c.segment, c.region
ORDER BY dec_2023_mrr DESC;
```

| segment    | region               |   dec_2023_mrr |
|:-----------|:---------------------|---------------:|
| Enterprise | North America        |       269796   |
| SMB        | North America        |       219788   |
| Mid-Market | North America        |       218518   |
| Enterprise | Europe               |       191728   |
| SMB        | Europe               |       176322   |
| Mid-Market | Europe               |       176044   |
| SMB        | Asia-Pacific         |       104294   |
| Mid-Market | Asia-Pacific         |        95129.6 |
| Enterprise | Asia-Pacific         |        75171.6 |
| SMB        | Latin America        |        63628.1 |
| Enterprise | Latin America        |        38180.2 |
| Mid-Market | Latin America        |        34999.7 |
| Enterprise | Middle East & Africa |        32995.8 |
| Mid-Market | Middle East & Africa |        23763.1 |
| SMB        | Middle East & Africa |         6361.2 |

---

### Product Usage Analysis

A `STRING_SPLIT` view (`expanded_features`) was used to unpivot the pipe-delimited `features_used` column for feature-level analysis.

```sql
CREATE VIEW expanded_features AS
SELECT customer_id, month, value AS feature
FROM product_usage
CROSS APPLY STRING_SPLIT(features_used, '|');
```

---

#### Q7 — How often is each feature used?

```sql
SELECT feature, COUNT(*) AS usage_count
FROM expanded_features
GROUP BY feature
ORDER BY usage_count DESC;
```

| feature      |   usage_count |
|:-------------|--------------:|
| Automations  |          8849 |
| API          |          8813 |
| Integrations |          8801 |
| Analytics    |          8786 |
| Exports      |          8771 |
| Dashboard    |          8770 |
| Reports      |          8765 |
| User Mgmt    |          8754 |

---

#### Q8 — How many unique customers use each feature?

```sql
SELECT feature, COUNT(DISTINCT customer_id) AS customers_using_feature
FROM expanded_features
GROUP BY feature
ORDER BY customers_using_feature DESC;
```

| feature      |   customers_using_feature |
|:-------------|--------------------------:|
| Dashboard    |                       878 |
| Automations  |                       873 |
| API          |                       869 |
| Reports      |                       866 |
| Exports      |                       865 |
| User Mgmt    |                       859 |
| Analytics    |                       858 |
| Integrations |                       855 |

---

#### Q9 — What is the average MRR associated with each feature?

```sql
SELECT f.feature, AVG(r.mrr) AS avg_mrr
FROM expanded_features f
JOIN monthly_revenue r ON f.customer_id = r.customer_id AND f.month = r.month
GROUP BY f.feature
ORDER BY avg_mrr DESC;
```

| feature      |   avg_mrr |
|:-------------|----------:|
| Reports      |   2098.98 |
| Analytics    |   2086.87 |
| Dashboard    |   2084    |
| Exports      |   2083.48 |
| User Mgmt    |   2080.83 |
| Integrations |   2078.38 |
| Automations  |   2070.84 |
| API          |   2069.18 |

---

### Sales Pipeline Analysis

---

#### Q10 — What is the average days in pipeline by industry?

```sql
SELECT industry, AVG(days_in_pipeline) AS avg_days_in_pipeline
FROM sales_pipeline
GROUP BY industry
ORDER BY avg_days_in_pipeline DESC;
```

| industry      |   avg_days_in_pipeline |
|:--------------|-----------------------:|
| E-commerce    |                   47.5 |
| EdTech        |                   46.8 |
| Manufacturing |                   46.5 |
| Media         |                   46.4 |
| Logistics     |                   46.3 |
| HealthTech    |                   46.2 |
| FinTech       |                   46.1 |
| Consulting    |                   44.2 |
| SaaS          |                   44.1 |
| Real Estate   |                   43.8 |

---

#### Q11 — Where do deals get stuck in the pipeline?

```sql
SELECT 
    stage,
    COUNT(*) * 1.0 / (SELECT COUNT(*) FROM sales_pipeline) * 100 AS stage_share
FROM sales_pipeline
GROUP BY stage
ORDER BY stage_share DESC;
```

| stage       |   count |   stage_share |
|:------------|--------:|--------------:|
| Lead        |    1061 |         30.31 |
| Qualified   |     798 |         22.8  |
| Demo        |     605 |         17.29 |
| Proposal    |     401 |         11.46 |
| Negotiation |     305 |          8.71 |
| Closed Won  |     196 |          5.6  |
| Closed Lost |     134 |          3.83 |

---

#### Q12 — What is the overall win rate?

```sql
SELECT AVG(CASE WHEN stage = 'Closed Won' THEN 1.0 ELSE 0 END) * 100 AS win_rate
FROM sales_pipeline;
```

**Win Rate: 5.6%**

---

### Subscription Analysis

---

#### Q13 — What is the average subscription length (months) by plan?

```sql
SELECT [plan], AVG(active_months) AS avg_subscription_months
FROM (
    SELECT customer_id, [plan], COUNT(*) AS active_months
    FROM subscriptions
    GROUP BY customer_id, [plan]
) t
GROUP BY [plan];
```

| plan       |   avg_subscription_months |
|:-----------|--------------------------:|
| Business   |                      10.5 |
| Enterprise |                      12.7 |
| Growth     |                       9.9 |
| Starter    |                       9.9 |

---

#### Q14 — What is the churn rate by plan?

```sql
SELECT [plan],
    AVG(CASE WHEN is_churned = 1 THEN 1.0 ELSE 0 END) * 100 AS churn_rate_pct
FROM subscriptions
GROUP BY [plan];
```

| plan       |   churn_rate_pct |
|:-----------|-----------------:|
| Business   |             1.41 |
| Enterprise |             1.18 |
| Growth     |             1.76 |
| Starter    |             2.69 |

> Starter plan has the highest churn rate at **2.69%**, over twice that of Enterprise (**1.18%**), suggesting lower-tier customers are less sticky.

---

#### Q15 — How many upgrades have occurred?

```sql
SELECT COUNT(*) AS num_upgrades
FROM subscriptions
WHERE event_type = 'Upgrade';
```

**Total Upgrades: 664**

---

### Support Tickets Analysis

---

#### Q16 — What is the average resolution time by priority and category?

```sql
SELECT priority, category, AVG(resolution_hours) AS avg_resolution_hours
FROM support_tickets
GROUP BY priority, category
ORDER BY avg_resolution_hours DESC;
```

| priority   | category        |   avg_resolution_hours |
|:-----------|:----------------|-----------------------:|
| Low        | Billing         |                  73.58 |
| Low        | Performance     |                  71.96 |
| Low        | Technical Bug   |                  71.82 |
| Low        | Account         |                  71.16 |
| Low        | Integration     |                  70.92 |
| Low        | Onboarding      |                  70.7  |
| Low        | Feature Request |                  70.52 |
| Medium     | Billing         |                  28.85 |
| Medium     | Performance     |                  28.4  |
| Medium     | Account         |                  28.03 |
| Medium     | Technical Bug   |                  27.96 |
| Medium     | Integration     |                  27.77 |
| Medium     | Onboarding      |                  27.39 |
| Medium     | Feature Request |                  27.32 |
| High       | Technical Bug   |                  13.62 |

---

#### Q17 — What is the distribution of tickets by category and channel?

```sql
SELECT category, COUNT(*) AS ticket_count FROM support_tickets GROUP BY category ORDER BY ticket_count DESC;
SELECT channel, COUNT(*) AS ticket_count FROM support_tickets GROUP BY channel ORDER BY ticket_count DESC;
```

**By Category**

| category        |   ticket_count |
|:----------------|---------------:|
| Technical Bug   |           1519 |
| Performance     |           1513 |
| Feature Request |           1485 |
| Account         |           1456 |
| Billing         |           1444 |
| Onboarding      |           1443 |
| Integration     |           1364 |

**By Channel**

| channel           |   ticket_count |
|:------------------|---------------:|
| Portal            |           2148 |
| Phone             |           2117 |
| Email             |           2002 |
| Slack Integration |           1993 |
| In-App Chat       |           1964 |

---

#### Q18 — What is the average CSAT score by channel?

```sql
SELECT channel, AVG(csat_score) AS avg_csat_score
FROM support_tickets
GROUP BY channel
ORDER BY avg_csat_score DESC;
```

| channel           |   avg_csat_score |
|:------------------|-----------------:|
| Portal            |             3.86 |
| Slack Integration |             3.84 |
| Phone             |             3.83 |
| In-App Chat       |             3.81 |
| Email             |             3.81 |

---

#### Q19 — What is the distribution of tickets by plan?

```sql
SELECT [plan], COUNT(*) AS ticket_count
FROM support_tickets
GROUP BY [plan]
ORDER BY ticket_count DESC;
```

| plan       |   ticket_count |
|:-----------|---------------:|
| Starter    |           3666 |
| Growth     |           3100 |
| Business   |           2269 |
| Enterprise |           1189 |

---

#### Q20 — What is the average resolution time by plan?

```sql
SELECT [plan], AVG(resolution_hours) AS avg_resolution_hours
FROM support_tickets
GROUP BY [plan];
```

| plan       |   avg_resolution_hours |
|:-----------|-----------------------:|
| Business   |                  38.3  |
| Enterprise |                  37.88 |
| Growth     |                  38.56 |
| Starter    |                  38.24 |

---

## Tech Stack

- **Database:** Microsoft SQL Server
- **ETL:** Raw staging tables → typed clean tables via `TRY_CAST`
- **Views:** `customer_summary`, `expanded_features`
- **Language:** T-SQL
