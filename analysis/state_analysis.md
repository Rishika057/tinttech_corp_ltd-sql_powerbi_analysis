# State Analysis

## Business Objective

To evaluate state-wise business performance by analyzing customer distribution, revenue generation, order fulfillment, cancellations, revenue loss, and customer complaints.

---

## 1. State-wise Performance Analysis

### Business Question

Which states contribute the most revenue, and which states experience the highest cancellations and revenue loss?

---

### SQL Query & Output

```sql
WITH All_States AS (
    SELECT State, COUNT(*) AS Total_Customers
    FROM Customers
    GROUP BY State
),

State_Revenue_Analysis AS (
    SELECT
        c.State,
        COUNT(*) AS Successful_Orders,
        SUM(o.TotalAmount) AS Revenue_Generated
    FROM Orders o
    INNER JOIN Customers c USING(CustomerID)
    WHERE o.Status != 'Cancelled'
    GROUP BY c.State
),

State_Cancellation_Analysis AS (
    SELECT
        c.State,
        COUNT(*) AS Cancelled_Orders,
        SUM(o.TotalAmount) AS Revenue_Loss
    FROM Orders o
    INNER JOIN Customers c USING(CustomerID)
    WHERE o.Status = 'Cancelled'
    GROUP BY c.State
),

State_Analysis AS (
    SELECT
        a.State,
        a.Total_Customers,
        COALESCE(sre.Successful_Orders,0) AS Successful_Orders,
        COALESCE(sca.Cancelled_Orders,0) AS Cancelled_Orders,
        ROUND(
            (COALESCE(sca.Cancelled_Orders,0) * 100.0) /
            NULLIF(COALESCE(sre.Successful_Orders,0) + COALESCE(sca.Cancelled_Orders,0), 0),
        2) AS Cancellation_Rate,
        COALESCE(sre.Revenue_Generated,0) AS Revenue_Generated,
        COALESCE(sca.Revenue_Loss,0) AS Revenue_Loss,
        ROUND(
            (COALESCE(sca.Revenue_Loss,0) * 100.0) /
            NULLIF(COALESCE(sre.Revenue_Generated,0) + COALESCE(sca.Revenue_Loss,0), 0),
        2) AS Revenue_Loss_Rate
    FROM All_States a
    LEFT JOIN State_Revenue_Analysis sre USING (State)
    LEFT JOIN State_Cancellation_Analysis sca USING (State)
)

SELECT *,
DENSE_RANK() OVER(ORDER BY Revenue_Generated DESC) AS Revenue_Rank
FROM State_Analysis
ORDER BY Revenue_Generated DESC;
```

Result:

| State         | Total Customers | Successful Orders | Cancelled Orders | Cancellation Rate | Revenue Generated | Revenue Loss | Revenue Loss Rate | Revenue Rank |
| ------------- | --------------- | ----------------- | ---------------- | ----------------- | ----------------- | ------------ | ----------------- | ------------ |
| Maharashtra   | 20              | 91                | 9                | 9.00%             | ₹7,60,000         | ₹88,650      | 10.45%            | 1            |
| Telangana     | 11              | 56                | 0                | 0.00%             | ₹5,71,900         | ₹0           | 0.00%             | 2            |
| Tamil Nadu    | 12              | 58                | 4                | 6.45%             | ₹5,44,950         | ₹28,600      | 4.99%             | 3            |
| Kerala        | 11              | 56                | 0                | 0.00%             | ₹4,55,600         | ₹0           | 0.00%             | 4            |
| Uttar Pradesh | 8               | 38                | 0                | 0.00%             | ₹3,78,050         | ₹0           | 0.00%             | 5            |
| Delhi         | 11              | 51                | 5                | 8.93%             | ₹3,59,500         | ₹45,000      | 11.12%            | 6            |
| Gujarat       | 8               | 38                | 0                | 0.00%             | ₹3,24,450         | ₹0           | 0.00%             | 7            |
| Karnataka     | 11              | 14                | 42               | 75.00%            | ₹1,47,050         | ₹2,78,300    | 65.43%            | 8            |
| Rajasthan     | 8               | 0                 | 38               | 100.00%           | ₹0                | ₹2,67,800    | 100.00            | 9            |

---

### Observations

- Maharashtra emerged as the company's strongest market, ranking first in revenue generation and order volume.
- Telangana generated high revenue despite having a smaller customer base, indicating a high-value customer segment.
- Tamil Nadu maintained stable performance across revenue and cancellations.
- Karnataka recorded a high cancellation rate leading to significant revenue loss.
- Rajasthan generated no realized revenue during the analysis period due to a 100% cancellation rate. Further customer-level analysis revealed that all customers in Rajasthan belonged to the decoration-business segment, which was also heavily represented among cancelled orders.
- Kerala, Uttar Pradesh, and Gujarat showed stable operational performance with no major anomalies.

---

### Business Insights

- Revenue is concentrated in a few high-performing states.
- Karnataka and Rajasthan are major contributors to revenue leakage.
- Customer count alone does not determine revenue performance.
- Operational efficiency varies significantly across states.

---

### Recommendations

- Investigate cancellation causes in Karnataka and Rajasthan.
- Analyze high-value customer behavior in Telangana.
- Replicate operational success patterns from Maharashtra and Tamil Nadu.

---

## 2. State-wise Complaint Analysis

### Business Question

How are customer complaints distributed across different states?

---

### SQL Query & Output

```sql
SELECT  
    c.State,
    COUNT(*) AS Complaint_Count
FROM Complaints co
INNER JOIN Customers c USING (CustomerID)
GROUP BY c.State
ORDER BY Complaint_Count DESC;
```
Result:

| State | Complaint Count |
|------|----------------|
| Tamil Nadu | 4 |
| Maharashtra | 4 |
| Delhi | 3 |
| Karnataka | 3 |
| Telangana | 3 |
| Kerala | 3 |

---

### Observations

- Maharashtra and Tamil Nadu recorded the highest complaint counts.
- Complaint distribution is relatively balanced across states.
- Karnataka shows both high cancellations and notable complaints.
- No extreme complaint outliers across states.

---

### Business Insights

- High revenue states can still have moderate complaint counts.
- Complaint volume alone is not a direct indicator of poor performance.
- Karnataka requires closer operational review due to combined risk signals.

---

### Recommendations

- Introduce complaint categorization (delivery, quality, service, etc.).
- Track resolution time and complaint severity.
- Correlate complaints with cancellations for deeper insights.

---
