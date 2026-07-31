# Trend Analysis

## Business Objective

Analyze revenue trends, cancellation patterns, customer acquisition trends, and product launch performance to understand business growth, product adoption, and operational efficiency over time.

--- 

### Business Questions

1. How did revenue and order volumes change between 2024 and 2025?
2. How did cancellation trends evolve over time?
3. What is the customer acquisition distribution by joining year?
4. Are newly launched products generating sufficient sales?
5. Which launch-year products experience the highest cancellation rates?

---

### SQL Query

```sql
SELECT DISTINCT YEAR(OrderDate) AS Order_Years FROM Orders;
```
Result:

| Order_Years | 
| ----------- | 
| 2024        |
| 2025        |

```sql
WITH Trend_Analysis_2024 AS
(
SELECT MONTH(OrderDate) AS Month, COUNT(*) AS Total_Orders_2024, SUM(TotalAmount) AS Revenue_2024
FROM Orders
WHERE YEAR(OrderDate) = 2024 AND Status != 'Cancelled'
GROUP BY Month
),
Trend_Analysis_2025 AS
(
SELECT MONTH(OrderDate) AS Month, COUNT(*) AS Total_Orders_2025, SUM(TotalAmount) AS Revenue_2025
FROM Orders
WHERE YEAR(OrderDate) = 2025 AND Status != 'Cancelled'
GROUP BY Month
)
SELECT tafr.Month, tafr.Total_Orders_2024, tafe.Total_Orders_2025, (tafr.Total_Orders_2024 - tafe.Total_Orders_2025) AS Order_Difference, tafr.Revenue_2024, tafe.Revenue_2025, (tafr.Revenue_2024 - tafe.Revenue_2025) AS Revenue_Difference
FROM Trend_Analysis_2024 tafr
INNER JOIN Trend_Analysis_2025 tafe USING (Month)
ORDER BY Month;
```
Result:

| Month | Total_Orders_2024 | Total_Orders_2025 | Order_Difference | Revenue_2024 | Revenue_2025 | Revenue_Difference |
| ----- | ----------------- | ----------------- | ---------------- | ------------ | ------------ | ------------------ |
| 1     | 27                | 12                | 15               | ₹2,40,400.00 | ₹95,000.00   | ₹1,45,400.00       |
| 2     | 25                | 11                | 14               | ₹2,24,950.00 | ₹96,450.00   | ₹1,28,500.00       |
| 3     | 28                | 13                | 15               | ₹2,36,450.00 | ₹1,14,500.00 | ₹1,21,950.00       |
| 4     | 27                | 12                | 15               | ₹2,45,000.00 | ₹1,11,850.00 | ₹1,33,150.00       |
| 5     | 27                | 12                | 15               | ₹2,52,500.00 | ₹1,03,350.00 | ₹1,49,150.00       |
| 6     | 27                | 12                | 15               | ₹2,38,250.00 | ₹1,14,150.00 | ₹1,24,100.00       |
| 7     | 18                | 13                | 5                | ₹1,37,200.00 | ₹1,14,850.00 | ₹22,350.00         |
| 8     | 15                | 12                | 3                | ₹1,37,600.00 | ₹1,00,250.00 | ₹37,350.00         |
| 9     | 14                | 12                | 2                | ₹1,08,900.00 | ₹98,700.00   | ₹10,200.00         |
| 10    | 16                | 12                | 4                | ₹1,50,800.00 | ₹1,12,050.00 | ₹38,750.00         |
| 11    | 15                | 12                | 3                | ₹1,48,700.00 | ₹1,04,150.00 | ₹44,550.00         |
| 12    | 17                | 13                | 4                | ₹1,46,800.00 | ₹1,08,650.00 | ₹38,150.00         |

```sql
WITH Cancellations_2024 AS
(
SELECT MONTH(OrderDate) AS Month, COUNT(*) AS Cancellation_2024, SUM(TotalAmount) AS Revenue_Loss_2024
FROM Orders
WHERE YEAR(OrderDate) = 2024 AND Status = 'Cancelled'
GROUP BY Month
),
Cancellations_2025 AS
(
SELECT MONTH(OrderDate) AS Month, COUNT(*) AS Cancellation_2025, SUM(TotalAmount) AS Revenue_Loss_2025
FROM Orders
WHERE YEAR(OrderDate) = 2025 AND Status = 'Cancelled'
GROUP BY Month
)
SELECT tafr.Month, tafr.Cancellation_2024, tafe.Cancellation_2025, (tafr.Cancellation_2024 - tafe.Cancellation_2025) AS Cancel_Difference, tafr.Revenue_Loss_2024, tafe.Revenue_Loss_2025, (tafr.Revenue_Loss_2024 - tafe.Revenue_Loss_2025) AS Revenue_Loss_Difference
FROM Cancellations_2024 tafr
INNER JOIN Cancellations_2025 tafe USING (Month)
ORDER BY Month;
```
Result:

| Month | Cancellation_2024 | Cancellation_2025 | Cancel_Difference | Revenue_Loss_2024 | Revenue_Loss_2025 | Revenue_Loss_Difference |
| ----- | ----------------- | ----------------- | ----------------- | ----------------- | ----------------- | ----------------------- |
| 1     | 6                 | 3                 | 3                 | ₹48,650.00        | ₹27,700.00        | ₹20,950.00              |
| 2     | 7                 | 3                 | 4                 | ₹41,800.00        | ₹19,350.00        | ₹22,450.00              |
| 3     | 6                 | 3                 | 3                 | ₹47,100.00        | ₹17,450.00        | ₹29,650.00              |
| 4     | 6                 | 3                 | 3                 | ₹40,750.00        | ₹25,100.00        | ₹15,650.00              |
| 5     | 7                 | 3                 | 4                 | ₹40,350.00        | ₹21,200.00        | ₹19,150.00              |
| 6     | 6                 | 3                 | 3                 | ₹56,100.00        | ₹16,750.00        | ₹39,350.00              |
| 7     | 5                 | 3                 | 2                 | ₹42,500.00        | ₹21,700.00        | ₹20,800.00              |
| 8     | 3                 | 3                 | 0                 | ₹17,150.00        | ₹27,250.00        | -₹10,100.00             |
| 9     | 4                 | 3                 | 1                 | ₹35,750.00        | ₹21,300.00        | ₹14,450.00              |
| 10    | 3                 | 4                 | -1                | ₹13,650.00        | ₹25,150.00        | -₹11,500.00             |
| 11    | 3                 | 3                 | 0                 | ₹13,650.00        | ₹28,400.00        | -₹14,750.00             |
| 12    | 5                 | 3                 | 2                 | ₹45,700.00        | ₹13,850.00        | ₹31,850.00              |


```sql
SELECT JoinedYear, COUNT(*) AS Customers_Joined
FROM Customers
GROUP BY JoinedYear;
```
Result:

| Joined Year | Customers Joined |
| ----------- | ---------------- |
| 2019        | 25               |
| 2020        | 25               |
| 2021        | 25               |
| 2022        | 25               |

```sql
SELECT LaunchYear, COUNT(*) AS Count
FROM Paints
GROUP BY LaunchYear;
```
Result:

| Launch Year | Products Launched |
| ----------- | ----------------- |
| 2023        | 49                |
| 2024        | 50                |
| 2025        | 51                |

```sql
mysql> SELECT p.LaunchYear, COUNT(*) AS Orders_Count
FROM Orders o
INNER JOIN Paints p USING (ColorID)
WHERE Status != 'Cancelled'
GROUP BY p.LaunchYear
ORDER BY Orders_Count DESC;
```
Result:

| Launch Year | Successful Orders |
| ----------- | ----------------- |
| 2023        | 136               |
| 2024        | 134               |
| 2025        | 132               |

```sql
SELECT p.LaunchYear, COUNT(*) AS Orders_Count
FROM Orders o
INNER JOIN Paints p USING (ColorID)
WHERE Status = 'Cancelled'
GROUP BY p.LaunchYear
ORDER BY Orders_Count DESC;
```
Result:

| Launch Year | Cancelled Orders |
| ----------- | ---------------- |
| 2025        | 35               |
| 2024        | 32               |
| 2023        | 31               |

---

### Observations

- Order volume and revenue were significantly higher in 2024 compared to 2025 across all months.
- The largest revenue gap occurred during the first half of the year, particularly in May (₹1,49,150 difference).
- Monthly successful orders in 2024 ranged between 14–28 orders, while 2025 remained relatively stable between 11–13 orders.
- Cancellation counts were generally lower in 2025 than in 2024, indicating improved order fulfillment performance.
- June recorded the highest reduction in revenue loss, with ₹39,350 less revenue lost due to cancellations in 2025.
- A few months (August, October, and November) experienced higher cancellation-related revenue loss in 2025 despite similar or lower cancellation counts.
- Customer acquisition remained perfectly balanced, with 25 customers joining in each year from 2019–2022
- Product launches increased steadily from 49 products in 2023 to 51 products in 2025.
- Despite more products being launched each year, successful orders declined slightly from 136 (2023) to 132 (2025).
- Products launched in 2025 generated the highest number of cancellations (35 orders), followed by 2024 (32 orders) and 2023 (31 orders).

---

### Business Insights

- The business experienced a noticeable decline in demand and revenue generation during 2025 compared to 2024.
- Lower cancellations in 2025 suggest operational improvements, but reduced order volume indicates that demand generation remains a larger concern than fulfillment efficiency.
- Revenue performance appears to be driven more by customer purchasing activity than by cancellation rates alone.
- New product introductions are increasing annually, but newer products are not translating into proportionally higher successful sales.
- Products launched in 2025 exhibit the highest cancellation volume, suggesting potential issues with product-market fit, pricing, inventory planning, or customer expectations.
- Stable customer acquisition numbers indicate that the business is attracting customers consistently, but customer growth alone is not sufficient to maintain revenue growth.
- The declining success rate of recently launched products may indicate increasing competition among products within the portfolio.

---

### Recommendations

- Investigate the causes behind the substantial revenue decline observed in 2025 despite lower cancellation rates.
- Conduct product launch performance reviews to identify why newer products are generating higher cancellation volumes.
- Focus marketing and sales efforts during historically strong periods (January–June) to recover lost revenue momentum.
- Analyze customer purchase frequency and retention patterns to determine whether existing customers are reducing their order volumes.
- Implement post-launch monitoring for newly introduced products, including cancellation tracking, customer feedback analysis, and sales performance reviews.
- Prioritize investment in high-performing product categories while reassessing underperforming newly launched products.
- Develop monthly performance dashboards that monitor revenue, successful orders, cancellations, and revenue loss trends to enable faster decision-making.
- Establish launch-success KPIs (sales conversion rate, cancellation rate, revenue contribution, repeat purchases) to evaluate future product introductions more effectively.

---

## Key Findings

### Revenue & Order Trends
- 2024 consistently generated higher revenue and order volumes than 2025.
- Revenue differences exceeded ₹1 Lakh in most months during the first half of the year.
- The largest revenue gap occurred in May, where 2024 outperformed 2025 by approximately ₹1.49 Lakh.
- Order volume differences narrowed during the second half of the year.

---

### Cancellation Trends

- Cancellation counts generally declined in 2025 compared to 2024.
- Revenue loss due to cancellations reduced in most months.
- However, August, October, and November 2025 recorded higher revenue losses than the corresponding months in 2024.
- Operational improvements appear to have reduced cancellation frequency, but some high-value cancellations still occurred.

---
