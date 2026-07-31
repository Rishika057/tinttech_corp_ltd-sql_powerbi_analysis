# Revenue and Orders Analysis

## Business Objective

To evaluate overall business performance by analyzing order fulfillment, revenue generation, revenue loss due to cancellations, and invoice-payment alignment.

---

## 1. Order Split-Up

### Business Question
What is the distribution of order statuses?

---

### SQL Query & Output

```sql
SELECT Status, COUNT(*) AS Total
FROM Orders
GROUP BY Status;
```
Result:

| Order Status | Count |
| ------------ | ----- |
| Delivered    | 302   |
| Pending      | 100   | 
| Cancelled    | 98    | 

---

### Observation
- Out of 500 total orders, 302 orders (60.4%) were successfully delivered.
- 100 orders (20.0%) remain pending and require operational follow-up.
- 98 orders (19.6%) were cancelled, indicating that nearly 1 in every 5 orders did not reach completion.

---

### Business Insight

- The majority of orders are successfully fulfilled, demonstrating stable operational performance.
- However, a cancellation rate approaching 20% is significant and may negatively impact revenue realization and customer satisfaction.
- Pending orders represent unrealized revenue and should be monitored closely to prevent future cancellations.

---

### Recommendations

- Investigate the primary reasons behind order cancellations.
- Monitor pending orders regularly to improve fulfillment rates.
- Establish cancellation tracking mechanisms to identify recurring operational issues.

---

## 2. Revenue Analysis

### Business Question

How much revenue was generated and how much was lost due to cancellations?

---

### SQL Query & Output

```sql
SELECT SUM(TotalAmount) AS Total_Revenue_Potential
FROM Orders;
```
Result:

| Total_Revenue_Potential           | 
| --------------------------------- | 
| 4249850.00                        | 

```sql
SELECT SUM(TotalAmount) AS Actual_Revenue
FROM Orders
WHERE Status != 'Cancelled';
```
Result:

| Actual_Revenue                    | 
| --------------------------------- | 
| 3541500.00                        | 

```sql
SELECT SUM(TotalAmount) AS Revenue_Loss
FROM Orders
WHERE Status = 'Cancelled';
```
Result:

| Revenue_Loss                      | 
| --------------------------------- | 
| 708350.00                         | 

---
 
### Observation

- Nearly ₹7.08 lakh of potential revenue was lost due to cancellations.
- Cancellation-related revenue loss accounts for ~16.67%.

---

### Insight

- Revenue leakage is primarily driven by order cancellations rather than lack of demand.
- Recovering even a portion of cancelled orders could significantly improve overall revenue without acquiring additional customers.
- Reducing cancellations presents a direct opportunity for revenue growth.

---

### Recommendations

- Analyze cancellation patterns by customer, product, and state.
- Implement proactive customer communication to reduce cancellations.
- Track cancellation reasons to support future business decision-making.

---

## 3. Invoice Validation Analysis

### Business Question

Are invoices aligned with order statuses, and how effectively is revenue being collected?

---

### SQL Query & Output
```sql
SELECT
o.Status,
SUM(i.AmountDue) AS DueAmount,
SUM(i.AmountPaid) AS PaidAmount,
SUM(i.AmountDue - i.AmountPaid) AS Outstanding
FROM Invoices i
INNER JOIN Orders o USING (OrderID)
GROUP BY o.Status;
```
Result:

| Status    | Due Amount | Paid Amount | Outstanding |
| --------- | ---------: | ----------: | ----------: |
| Delivered | ₹26,69,450 |  ₹26,69,450 |          ₹0 |
| Pending   |  ₹8,72,050 |   ₹4,23,875 |   ₹4,48,175 |
| Cancelled |  ₹7,08,350 |      ₹6,400 |   ₹7,01,950 |

---

### Observation

- Delivered orders are fully paid.
- Pending orders have ₹4.48 lakh outstanding.
- Cancelled orders contain ₹6,400 recorded payments.

---

### Business Insights

- Payment collection processes appear highly effective for completed orders.
- Pending orders represent a significant source of future cash inflow.
- Financial visibility is limited for cancelled orders due to the absence of refund-tracking information.

---

### Recommendations

- Introduce refund-status tracking for cancelled orders.
- Monitor pending invoices to improve payment collection rates.
- Implement payment reconciliation procedures for cancelled transactions.

---

### Limitation
Refund tracking is missing from dataset.

---
