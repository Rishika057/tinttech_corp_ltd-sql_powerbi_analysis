# Customer Analysis

## Business Objective
To understand customer purchasing behavior, identify high-value customers, analyze cancellation patterns, evaluate complaint trends, and segment customers based on revenue contribution.

---

## 1. Customer Base Overview

### Business Question

Who are TintTech's customers, and what type of market does the company primarily serve?

---

### SQL Query & Output

```sql
SELECT COUNT(*) AS Customers_Count
FROM Customers;
```
Result:

| Customers_Count       | 
| --------------------- | 
|                   100 | 

```sql
SELECT CustomerName
FROM Customers
LIMIT 10;
```
Result: 

| CustomerName          | 
| --------------------- | 
| Arjun Constructions   |        
| Priya Interiors       |            
| Run Builders          |            
| Meena Decorations     |            
| Suresh Painters       |            
| Kavitha Constructions |            
| Raj Interiors         |            
| Anitha Builders       |            
| Vikram Decorations    |            
| Deepa Painters        |            

---

### Observations

- All customers belong to professional business segments such as painting contractors, interior design firms, builders, and construction companies.
- No individual retail customers are present in the customer database.

---

### Business Insights

- TintTech operates primarily as a Business-to-Business (B2B) paint supplier.
- Revenue depends heavily on commercial and project-based customers rather than individual consumers.

---

### Recommendations

- Develop customer retention strategies focused on contractors, builders, and interior design firms.
- Consider expanding into retail channels if business growth requires diversification.

---

## 2. Top Customer Contribution Analysis

### Business Question

Which customers contribute the most revenue?

---

### SQL Query & Output

```sql
WITH Total_Revenue AS
(
SELECT c.CustomerName, COUNT(*) AS Total_Orders, SUM(o.TotalAmount) AS Revenue_Contributed
FROM Orders o
INNER JOIN Customers c USING (CustomerID)
WHERE Status != 'Cancelled'
GROUP BY c.CustomerName
ORDER BY Revenue_Contributed DESC
LIMIT 10
)
SELECT *, SUM(Revenue_Contributed) OVER(ORDER BY Revenue_Contributed DESC) AS Revenue_From_Top_10_Customers
FROM Total_Revenue;
```
Result:

| CustomerName          | Total_Orders | Revenue_Contributed |
| --------------------- | -----------: | ------------------: |
| Suresh Painters       |            6 |             ₹77,300 |
| Priya Interiors       |            6 |             ₹74,550 |
| Ilavarasan Painters   |            5 |             ₹69,550 |
| Revathi Constructions |            6 |             ₹65,450 |
| Karthik Constructions |            6 |             ₹63,100 |
| Deepa Painters        |            6 |             ₹61,200 |
| Bharathi Builders     |            6 |             ₹60,600 |
| Ilango Painters       |            5 |             ₹59,950 |
| Raj Interiors         |            6 |             ₹59,350 |
| Omar Painters         |            5 |             ₹59,000 |

---

### Observations

- The Top 10 customers contributed between ₹59,000 and ₹77,300 each.
- Most top customers placed between 5 and 6 successful orders.
- Higher order count does not always translate into higher revenue contribution.
- The Top 10 customers generated ₹6,50,050 in revenue.

---

### Business Insights

- Revenue is supported by a balanced group of high-value customers rather than a single dominant customer.
- Repeat purchasing behavior plays a significant role in revenue generation.
- Revenue concentration remains relatively low, reducing dependency risk.

---

### Recommendations

- Develop loyalty programs for repeat customers.
- Monitor high-value customer purchasing trends.
- Strengthen relationships with top contributors to improve retention.

---

## 3. Customer Cancellation Analysis

### Business Question
Which customers contribute most to order cancellations?

---

### SQL Query & Output

```sql
SELECT c.CustomerName, COUNT(*) AS Total_Orders_Cancelled
FROM Orders o
INNER JOIN Customers c USING (CustomerID)
WHERE Status = 'Cancelled'
GROUP BY c.CustomerName
ORDER BY Total_Orders_Cancelled DESC;
```
Result:

| CustomerName          | Total_Cancelled_Orders | 
| --------------------- | ---------------------: | 
| Lakshmi Decorations   |                      5 | 
| Devi Decorations      |                      5 | 
| Indra Decorations     |                      5 | 
| Nandha Decorations    |                      5 | 
| Sasi Decorations      |                      5 | 
| Xavier Decorations    |                      5 | 
| Chella Decorations    |                      5 | 
| Hari Decorations      |                      5 | 
| Meenakshi Decorations |                      5 | 
| Saranya Decorations   |                      5 | 
| Xena Decorations      |                      5 |
| Chelvan Decorations   |                      5 |
| Haseena Decorations   |                      5 |
| Manikandan Decorations|                      4 |
| Sudha Decorations     |                      4 |
| Xander Decorations    |                      4 |
| Cecilia Decorations   |                      4 |
| Meena Decorations     |                      4 |
| Vikram Decorations    |                      4 |
| Prakash Decorations   |                      4 |
| Kavitha Constructions |                      2 |
| Nithya Painters       |                      2 |
| Ganesh Painters       |                      1 |

---

### Validation

```sql
SELECT CustomerName FROM Customers
WHERE CustomerName LIKE '%decorations%';
```

Result:

| CustomerName          |
| --------------------- | 
| Lakshmi Decorations   | 
| Devi Decorations      |
| Indra Decorations     | 
| Nandha Decorations    | 
| Sasi Decorations      | 
| Xavier Decorations    | 
| Chella Decorations    | 
| Hari Decorations      | 
| Meenakshi Decorations | 
| Saranya Decorations   |
| Xena Decorations      |
| Chelvan Decorations   |
| Haseena Decorations   |
| Manikandan Decorations|
| Sudha Decorations     |
| Xander Decorations    |
| Cecilia Decorations   |
| Meena Decorations     |
| Vikram Decorations    |
| Prakash Decorations   |

---

### Observations

- Several customers recorded between 4 and 5 cancelled orders, indicating a concentration of cancellations among a relatively small customer group.
- Decoration-related businesses account for approximately 95% of all cancelled orders (93 out of 98 cancellations).
- All 20 customers with "Decorations" in their business name recorded at least one cancelled order.
- The highest cancellation frequencies were exclusively associated with decoration-related businesses.
- Although decoration businesses dominate cancellations, a small subset of them still generated successful revenue through completed orders.

---

### Business Insights

- Order cancellations are heavily concentrated within the decoration-business segment rather than being evenly distributed across the customer base.
- Customer segment appears to be a stronger predictor of cancellation behavior than individual customer activity alone.
- The presence of successful orders among some decoration businesses suggests that the segment is not inherently unprofitable; instead, the challenge appears to be converting orders into successful fulfillment.
- The concentration of cancellations within a single segment indicates a potential segment-specific operational or business issue.

---

### Recommendations

- Introduce customer-segment-based cancellation tracking.
- Analyze cancellation reasons specifically for decoration-related businesses.
- Implement stronger order confirmation and follow-up processes for high-cancellation customer segments.
- Monitor order-to-fulfillment conversion rates by customer segment to identify and address recurring issues.

---

## 4. Revenue Recovery Analysis

### Business Question
Do customers with cancelled orders also generate successful revenue?

---

### SQL Query & Output

```sql
SELECT c.CustomerName, COUNT(*) AS Successful_Orders, SUM(o.TotalAmount) AS Revenue_Contributed
FROM Orders o
INNER JOIN Customers c USING (CustomerID)
WHERE Status != 'Cancelled' AND
c.CustomerName IN (SELECT c.CustomerName FROM Orders o
INNER JOIN Customers c USING (CustomerID)
WHERE Status = 'Cancelled'
)
GROUP BY c.CustomerName
ORDER BY Revenue_Contributed DESC, 
```

Result:

| CustomerName          | Total_Orders | Revenue_Contributed |
| --------------------- | -----------: | ------------------: |
| Ganesh Painters       |            5 |             ₹39,050 |
| Nithya Painters       |            4 |             ₹36,700 |
| Kavitha Constructions |            4 |             ₹31,250 |
| Meena Decorations     |            6 |             ₹20,400 |
| Vikram Decorations    |            6 |             ₹20,000 |
| Lakshmi Decorations   |            1 |             ₹10,500 |
| Prakash Decorations   |            1 |              ₹8,900 |

---

### Observations

- Only 7 of the 23 customers associated with cancelled orders completed at least one successful purchase.
- The remaining 16 customers generated no realized revenue despite placing orders.
- Ganesh Painters generated the highest revenue among customers who also experienced cancellations.
- Four decoration-related businesses (Meena Decorations, Vikram Decorations, Lakshmi Decorations, and Prakash Decorations) successfully completed at least one order, demonstrating that revenue generation is possible within the segment.
- Despite this, most decoration-related businesses failed to convert their orders into realized revenue.

---

### Business Insights

- Most customers associated with cancellations fail to transition into consistent revenue-generating customers.
- The issue appears to be low order-to-fulfillment conversion rather than a complete lack of customer demand.
- While decoration-related businesses account for the majority of cancellations, a small subset of customers within the segment continues to generate revenue, suggesting that the segment itself is not inherently unprofitable.
- Revenue recovery from cancelled-order customers is concentrated among a limited number of customers.

---

### Recommendations

- Investigate why the majority of cancelled-order customers fail to convert into successful purchasers.
- Analyze order fulfillment, payment, pricing, and operational factors affecting decoration-related businesses.
- Develop targeted retention strategies for customers who have demonstrated successful purchasing behavior despite previous cancellations.
- Monitor conversion rates from first order to successful order completion across different customer segments.

---

## 5. Complaint Category Analysis

### Business Question

What types of complaints are most common?

---

### SQL Query & Output

```sql
SELECT COUNT(*) AS Complaints
FROM Complaints
```
Result:

| Complaints | 
| --------   | 
|         20 | 

```sql
SELECT Category, COUNT(*) AS Category_of_Complaints
FROM Complaints
GROUP BY Category;
```
Result:

| Category | Complaint_Count  |
| -------- | ---------------: | 
| Delivery |                4 | 
| Quality  |                4 | 
| Payment  |                4 | 
| Product  |                4 | 
| Service  |                4 | 

---

### Observations

- Delivery, Quality, Payment, Product, and Service complaints each account for 20% of total complaints.
- No single complaint category dominates customer dissatisfaction.

---

### Business Insights

- Customer issues are distributed evenly across multiple business functions.
- Improvement initiatives should target overall service quality rather than a single problem area.

---

### Recommendations

- Introduce complaint severity tracking.
- Record detailed complaint descriptions for root-cause analysis.

---

## 6. Complaint and Order Status Analysis

### Business Question
Do complaints contribute to order cancellations?

### SQL Query & Output

```sql
SELECT c.CustomerName, co.Category, o.Status
FROM Complaints co
INNER JOIN Customers c USING (CustomerID)
INNER JOIN Orders o USING (OrderID)
WHERE o.Status = 'Cancelled'
ORDER BY o.Status, co.Category;
```
Result:

| CustomerName          | Category | Status    |
| --------------------- | -------: | --------: |
| Kavitha Constructions | Delivery | Cancelled |
| Lakshmi Decorations   | Payment  | Cancelled |
| Nithya Painters       | Service  | Cancelled |

---

### Observations

- Only 3 of 20 complaints were associated with cancelled orders.
- Payment, delivery, and service complaints appeared among cancelled orders.
- Lakshmi Decorations, being one of the customer with the highest complaint count, has raised a complaint regarding payment. This may indicate a potential relationship between payment issues and customer cancellations.
- On futher analysis on payment issue, three were associated with successfully delivered orders, while only one was linked to a cancelled order. This indicates that payment issues may not necessarily prevent order fulfillment and could instead be related to billing disputes, payment processing difficulties, invoice concerns, or post-delivery payment experiences.

---

### Business Insights

- Complaints do not automatically result in cancellations.
- Customer dissatisfaction may continue even after successful order fulfillment.
- Payment-related issues may contribute to some cancellations but are not the sole driver.

---

### Recommendations

- Track complaint resolution outcomes.
- Analyze recurring complaint patterns by customer and category.
- Improve post-sale customer support processes.

---

## 7. Customer Segmentation Analysis

### Business Question
How are customers distributed across revenue segments?

---

### SQL Query & Output

```sql
WITH Customer_Segmentation AS
(
SELECT c.CustomerName, SUM(o.TotalAmount) AS Revenue_Contributed
FROM Orders o
INNER JOIN Customers c USING (CustomerID)
WHERE Status != 'Cancelled'
GROUP BY c.CustomerName
)

SELECT CASE
WHEN Revenue_Contributed > 55000 THEN 'VIP (> 55000)'
WHEN Revenue_Contributed BETWEEN 25000 AND 54999 THEN 'Regular (25000 - 54999)'
ELSE 'Occasional (< 25000)'
END AS Segment,
COUNT(*) AS Customers_Count,
SUM(Revenue_Contributed) AS Revenue_Contributed_Per_Segment,
ROUND(AVG(Revenue_Contributed),2) AS Average_Revenue_Per_Customer
FROM Customer_Segmentation
GROUP BY Segment
ORDER BY Segment DESC;

```
Result:

| Segment                   | Customers | Revenue Contribution | Average Revenue |
| ------------------------- | --------: | -------------------: | --------------: |
| VIP (> ₹55,000)           |        12 |            ₹7,65,700 |         ₹63,808 |
| Regular (₹25,000–₹54,999) |        65 |           ₹26,48,150 |         ₹40,741 |
| Occasional (< ₹25,000)    |         7 |            ₹1,27,650 |         ₹18,236 |

---

### Observations

- Most customers belong to the Regular segment.
- VIP customers contribute substantial revenue despite their smaller numbers.
- Occasional customers contribute the least revenue.

--- 

### Business Insights

- Revenue generation is driven primarily by VIP and Regular customers.
- Converting Regular customers into VIP customers could significantly improve revenue.

---

### Recommendations

- Develop loyalty programs for VIP customers.
- Implement upselling initiatives for Regular customers.
- Create re-engagement campaigns for Occasional customers.

---

## Key Findings

- TintTech operates primarily as a Business-to-Business (B2B) paint supplier, serving contractors, builders, interior design firms, and decoration businesses.
- Revenue is diversified across multiple high-value customers, with the Top 10 customers contributing approximately 18.36% of realized revenue.
- Customer cancellations are heavily concentrated within the decoration-business segment, which accounts for approximately 95% of all cancelled orders.
- While decoration-related businesses dominate cancellations, a small subset of them successfully generated revenue, indicating that the challenge lies in order-to-fulfillment conversion rather than a complete lack of demand.
- Only 7 of the 23 customers associated with cancelled orders generated realized revenue, highlighting a significant conversion challenge.
- Complaint activity is evenly distributed across complaint categories, with no single issue emerging as the primary source of customer dissatisfaction.
- Most customers belong to the Regular segment, providing revenue stability through recurring purchases.
- VIP customers generate the highest average revenue per customer and represent the company's most valuable customer segment.
