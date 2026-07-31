# Department Budget & Employee Cost Analysis

## Business Objective

Evaluate how departmental budgets are distributed across the organization and determine whether employee workforce costs are aligned with budget allocations.

---

### Business Question
1. How many employees work in each department?
2. Which departments have the highest average employee salaries?
3. How does departmental budget allocation compare with workforce costs?
4. Which departments receive the largest organizational investment?

---

### SQL Query & Output

```sql
SELECT SUM(Budget) AS Total_Department_Budget
FROM Departments;
```
Result:

| Total_Monthly_Salary |
| -------------------: |
|           ₹24,77,000 |

```sql
SELECT SUM(Salary) AS Total_Monthly_Salary
FROM Employees;
```
Result:

| Total_Department_Budget |
| ----------------------: |
|            ₹4,10,00,000 |

```sql
SELECT d.DeptName, COUNT(*) AS Employees_Count, ROUND(AVG(e.Salary),2) AS Avg_Salary_Employee, d.Budget
FROM Employees e
INNER JOIN Departments d USING (DeptID)
GROUP BY d.DeptName, d.Budget
ORDER BY Avg_Salary_Employee DESC, Employees_Count DESC;
```
Result:

| DeptName        | Employees_Count | Avg_Salary_Employee |     Budget |
| --------------- | --------------: | ------------------: | ---------: |
| R&D             |               6 |          ₹58,000.00 | ₹70,00,000 |
| Finance         |               6 |          ₹53,666.67 | ₹60,00,000 |
| Marketing       |               7 |          ₹51,714.29 | ₹45,00,000 |
| Quality Control |               6 |          ₹51,500.00 | ₹35,00,000 |
| Production      |               7 |          ₹49,000.00 | ₹80,00,000 |
| Logistics       |               6 |          ₹44,333.33 | ₹40,00,000 |
| Sales           |               7 |          ₹44,142.86 | ₹50,00,000 |
| HR              |               5 |          ₹43,600.00 | ₹30,00,000 |

---

### Observations

* The organization has a total departmental budget of ₹4.10 Crore.
* Total monthly employee salary expenditure amounts to approximately ₹24.77 Lakh.
* The company generated approximately ₹35.42 Lakh in realized revenue from completed orders.
* Employee salary expenses alone account for nearly 70% of total realized revenue.
* R&D records the highest average employee salary (₹58,000).
* Production receives the highest departmental budget allocation (₹80 Lakh).
* Employee distribution is relatively balanced across departments, ranging from 5–7 employees.
* Finance, Marketing, Quality Control, and R&D maintain higher average salary levels compared to other departments.

---

### Business Insights

* Budget allocation is not solely determined by employee headcount.
* Production and R&D appear to be strategic functions receiving substantial organizational investment.
* Departments with higher average salaries likely require specialized skills and expertise.
* Workforce costs represent a significant operational expense and should be monitored alongside budget utilization.
* Nearly 70% of realized revenue is consumed by employee salary expenses, indicating that workforce productivity and operational efficiency play a critical role in overall profitability.

---

### Recommendations

* Track department-level budget utilization regularly.
* Monitor salary expenditure as a percentage of departmental budget.
* Implement employee performance tracking by defining department-specific KPIs and regularly measuring productivity, efficiency, and business impact.
* Assess whether higher-budget departments are delivering proportional business value.
* Use workforce cost analysis to support future hiring and resource allocation decisions.
* Establish department-level performance KPIs to evaluate return on budget investment.
* Focus on improving the revenue-to-payroll ratio through revenue growth initiatives, process optimization, and productivity improvements.
