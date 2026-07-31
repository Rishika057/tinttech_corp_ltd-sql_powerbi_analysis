# Product and Supplier Analysis

## Business Objective

Understand the composition of TintTech's product portfolio across paint types and finishes and Suppliers' contribution to identify product diversity, pricing patterns, and potential premium product segments.

---

## Paint Type and Finish Analysis

### Business Question

What does TintTech's product portfolio look like in terms of paint types and finishes?

---

### SQL Query

```sql
SELECT COUNT(*) AS Color_Count
FROM Paints
```
Result:

| Paint_Count  | 
| ------------ | 
|          150 | 

```sql
SELECT Type, COUNT(*) AS Total_Count, ROUND(AVG(Price),2) AS Avg_Price
FROM Paints
GROUP BY Type
ORDER BY Total_Count DESC, Avg_Price DESC;
```
Result:

| Type         | Total_Count | Avg_Price |
| ------------ | ----------: | --------: |
| Emulsion     |          22 |    ₹1,777 |
| Enamel       |          21 |    ₹1,545 |
| Primer       |          21 |    ₹1,493 |
| Interior     |          20 |    ₹1,670 |
| Anti-Fungal  |          20 |    ₹1,520 |
| Weatherproof |          20 |    ₹1,518 |
| Distemper    |          20 |    ₹1,440 |
| Exterior     |           6 |    ₹1,817 |

```sql
SELECT Finish, COUNT(*) AS Total_Count, ROUND(AVG(Price),2) AS Avg_Price
FROM Paints
GROUP BY Finish
ORDER BY Total_Count DESC, Avg_Price DESC;
```

Result:

| Finish   | Total_Count | Avg_Price |
| -------- | ----------: | --------: |
| Glossy   |          35 |    ₹1,589 |
| Matte    |          31 |    ₹1,594 |
| Satin    |          28 |    ₹1,509 |
| Eggshell |          22 |    ₹1,223 |
| Metallic |          19 |    ₹2,050 |
| Textured |          15 |    ₹1,577 |

---

### Observations

- TintTech offers 150 paint colors across 8 paint types and 6 finishes.
- Emulsion, Enamel, and Primer represent the largest product categories.
- Exterior paints form the smallest product segment.
- Metallic finishes command the highest average selling price among all finishes.

---

### Business Insights

- TintTech maintains a diversified product portfolio across both residential and commercial paint segments.
- Premium finishes such as Metallic contribute higher per-product value and may represent a premium revenue opportunity.
- The product mix appears balanced, reducing dependence on any single paint category.

---

## Revenue Analysis by Paint Type and Finish

### Business Question

Which paint categories and finishes generate the highest revenue?

---

### SQL Query & Output

```sql
SELECT p.Type, COUNT(*) AS Total_Orders, SUM(o.TotalAmount) AS Revenue_Generated
FROM Orders o
INNER JOIN Paints p USING (ColorID)
WHERE o.Status != 'Cancelled'
GROUP BY p.Type
ORDER BY Revenue_Generated DESC;
```
Result:

| Type         | Total_Orders | Revenue_Generated |
| ------------ | -----------: | ----------------: |
| Enamel       |           58 |         ₹5,34,550 |
| Interior     |           57 |         ₹5,29,750 |
| Emulsion     |           58 |         ₹5,28,450 |
| Weatherproof |           59 |         ₹5,05,450 |
| Primer       |           59 |         ₹4,92,400 |
| Anti-Fungal  |           51 |         ₹4,62,250 |
| Distemper    |           48 |         ₹3,81,250 |
| Exterior     |           12 |         ₹1,07,400 |

```sql
SELECT p.Finish, COUNT(*) AS Total_Orders, SUM(o.TotalAmount) AS Revenue_Generated
FROM Orders o
INNER JOIN Paints p USING (ColorID)
WHERE o.Status != 'Cancelled'
GROUP BY p.Finish
ORDER BY Revenue_Generated DESC;
```
Result:

| Finish   | Total_Orders | Revenue_Generated |
| -------- | -----------: | ----------------: |
| Glossy   |           91 |         ₹8,45,600 |
| Matte    |           90 |         ₹7,85,400 |
| Satin    |           71 |         ₹6,03,050 |
| Metallic |           48 |         ₹4,93,650 |
| Eggshell |           60 |         ₹4,18,300 |
| Textured |           42 |         ₹3,95,500 |

---

### Observations

- Enamel generated the highest revenue (₹5.35 lakh).
- Interior and Emulsion products closely followed Enamel in revenue contribution.
- Exterior paints generated the lowest revenue.
- Glossy finishes generated the highest revenue (₹8.46 lakh).
- Matte and Satin finishes also contributed significantly to total revenue.

---

### Business Insights

- Revenue generation is well distributed across multiple paint categories.
- Glossy and Matte finishes represent the strongest-performing finish segments, though they have ₹60,200 difference between them.
- Exterior paints currently occupy a niche market position with limited revenue contribution.

---

### Recommendations

- Continue prioritizing Enamel, Interior, and Emulsion products.
- Explore opportunities to expand sales of premium finishes.
- Evaluate the long-term demand potential of Exterior paints.

---

## Cancellation Analysis by Paint Type

### Business Question

Which product categories contribute most to cancellation-related revenue loss?

---

### SQL Query & Output

```sql
SELECT p.Type, COUNT(*) AS Total_Orders, SUM(o.TotalAmount) AS Revenue_Loss
FROM Orders o
INNER JOIN Paints p USING (ColorID)
WHERE o.Status = 'Cancelled'
GROUP BY p.Type
ORDER BY Revenue_Loss DESC;
```
Result:

| Type         | Total_Orders | Revenue_Loss |
| ------------ | -----------: | -----------: |
| Distemper    |           20 |    ₹1,38,400 |
| Enamel       |           13 |    ₹1,32,300 |
| Emulsion     |           16 |    ₹1,26,700 |
| Anti-Fungal  |           17 |    ₹1,01,800 |
| Primer       |           11 |      ₹80,550 |
| Interior     |           11 |      ₹68,650 |
| Weatherproof |            9 |      ₹54,850 |
| Exterior     |            1 |       ₹5,100 |

---

### Observations

- Distemper recorded the highest cancellation-related revenue loss (₹1.38 lakh).
- Enamel and Emulsion also experienced substantial cancellation losses.
- Exterior paints recorded minimal cancellation activity.

---

### Business Insights

- Distemper products contribute disproportionately to revenue leakage.
- Despite not being the highest revenue-generating category, Distemper represents the largest source of lost revenue.
- Product-specific issues may be affecting customer conversion within this category.

---

### Recommendations

- Investigate demand patterns for Distemper products.
- Track cancellation reasons at the product level.
- Review pricing, inventory availability, and product positioning for Distemper paints.

---

## Cancellation Analysis by Paint Finish

### Business Question

Which paint finishes experience the highest cancellation losses?

---

### SQL Query & Output

```sql
SELECT p.Finish, COUNT(*) AS Total_Orders, SUM(o.TotalAmount) AS Revenue_Loss
FROM Orders o
INNER JOIN Paints p USING (ColorID)
WHERE o.Status = 'Cancelled'
GROUP BY p.Finish
ORDER BY Revenue_Loss DESC;
```
Result:

| Finish   | Total_Orders | Revenue_Loss |
| -------- | -----------: | -----------: |
| Satin    |           21 |    ₹1,67,450 |
| Glossy   |           25 |    ₹1,54,000 |
| Metallic |           15 |    ₹1,34,050 |
| Eggshell |           17 |    ₹1,23,450 |
| Textured |            9 |      ₹66,650 |
| Matte    |           11 |      ₹62,750 |

---

### Observations

- Satin finishes generated the highest cancellation-related revenue loss.
- Metallic finishes generated ₹1.34 lakh in lost revenue despite lower order volumes.
- Glossy finishes recorded the highest number of cancelled orders.

---

### Business Insights

- Metallic finishes represent a premium but higher-risk segment.
- Cancellation losses within premium products can have a significant financial impact.
- Certain finish categories may require closer monitoring during the order lifecycle.

---

### Recommendations

- Review customer expectations for premium finishes.
- Monitor cancellation trends for Metallic and Satin products.
- Improve order confirmation and customer communication processes.

---

## Complaint Analysis by Paint Type and Finish

### Business Question

Which paint categories and finishes receive the highest number of customer complaints?

---

### SQL Query & Output

```sql
SELECT p.Type, COUNT(*) AS Complaint_Count
FROM Complaints c
INNER JOIN Orders o USING (OrderID)
INNER JOIN Paints p USING (ColorID)
GROUP BY p.Type
ORDER BY Complaint_Count DESC;
```
Result:
| Type         | Complaint_Count |
| ------------ | --------------: |
| Emulsion     |               3 |
| Enamel       |               3 |
| Primer       |               3 |
| Distemper    |               3 |
| Weatherproof |               2 |
| Anti-Fungal  |               2 |
| Exterior     |               2 |
| Interior     |               2 |

```sql
SELECT p.Finish, COUNT(*) AS Complaint_Count
FROM Complaints c
INNER JOIN Orders o USING (OrderID)
INNER JOIN Paints p USING (ColorID)
GROUP BY p.Finish
ORDER BY Complaint_Count DESC;
```
Result:

| Finish   | Complaint_Count |
| -------- | --------------: |
| Glossy   |               6 |
| Matte    |               5 |
| Satin    |               5 |
| Metallic |               2 |
| Textured |               1 |
| Eggshell |               1 |

---

### Observations

- Emulsion, Enamel, Primer, and Distemper each recorded 3 complaints.
- Complaint volumes were relatively balanced across paint categories.
- Glossy finishes recorded the highest complaint count (6 complaints).
- Matte and Satin finishes followed with 5 complaints each.
- Metallic finishes generated only 2 complaints despite being a premium paint finish.

---

### Business Insights

- No single paint type appears to be the dominant source of customer dissatisfaction.
- Complaint distribution suggests that operational and service factors may influence customer experience more than specific product categories.
- Higher complaint counts for Glossy finishes may partially reflect their higher sales volume.

---

### Recommendations

- Continue monitoring complaint trends at the product level.
- Collect detailed complaint descriptions to enable root-cause analysis.
- Track complaint rates relative to sales volume rather than absolute complaint counts

---

## Supplier Performance Analysis

### Business Question

Which suppliers contribute the most to realized revenue?

---

### SQL Query & Output

```sql
SELECT s.SupplierName, s.Rating, COUNT(*) AS Total_Orders, SUM(o.TotalAmount) AS Revenue_Generated
FROM Orders o
INNER JOIN Paints p USING (ColorID)
INNER JOIN Suppliers s USING (SupplierID)
WHERE o.Status != 'Cancelled'
GROUP BY s.SupplierName, s.Rating
ORDER BY Revenue_Generated DESC;
```
Result:

| SupplierName          | Rating | Total_Orders | Revenue_Generated |
| --------------------- | -----: | -----------: | ----------------: |
| NovaChem Industries   |    4.4 |           35 |         ₹3,65,950 |
| TruePigment Corp      |    4.3 |           36 |         ₹3,30,350 |
| PaintBase Solutions   |    4.7 |           36 |         ₹3,22,200 |
| TintBase Solutions    |    4.8 |           36 |         ₹3,20,450 |
| ChromaBase Ltd        |    4.5 |           36 |         ₹3,06,200 |
| HueCraft Materials    |    4.0 |           35 |         ₹3,00,100 |
| SpectraChem Supplies  |    4.2 |           35 |         ₹2,94,350 |
| ColorCraft Materials  |    4.1 |           36 |         ₹2,77,400 |
| PrimeColor Industries |    4.6 |           31 |         ₹2,61,100 |
| RawPigment Industries |    4.5 |           21 |         ₹1,96,800 |
| ColorBase Materials   |    4.2 |           18 |         ₹1,70,900 |
| ChemCoat Supplies     |    4.3 |           12 |         ₹1,17,100 |
| PigmentPro Ltd.       |    4.6 |           12 |         ₹1,07,950 |
| HueBase Corp.         |    4.0 |           13 |           ₹96,300 |
| PrimeChem Solutions   |    4.8 |           10 |           ₹74,350 |

---

### Observations

- NovaChem Industries generated the highest realized revenue (₹3.66 lakh).
- TruePigment Corp, PaintBase Solutions, and TintBase Solutions also contributed significantly.
- Revenue generation is distributed across multiple suppliers rather than being concentrated with a single supplier.
- Supplier ratings ranged from 4.0 to 4.8, with no clear relationship between rating and revenue generation.

---

### Business Insights

- TintTech maintains a diversified supplier network, reducing dependency on a single supplier.
- Supplier ratings alone do not determine revenue performance.
- Multiple suppliers contribute meaningfully to business operations and product availability.

---

### Recommendations

- Maintain supplier diversification to reduce supply-chain risk.
- Monitor supplier performance using revenue, cancellation, and complaint metrics collectively.

---

## Supplier Cancellation Analysis

### Business Question

Which suppliers contribute most to cancellation-related losses?

---

### SQL Query & Output

```sql
SELECT s.SupplierName,
       s.Rating,
       COUNT(*) AS Total_Cancelled_Orders,
       SUM(o.TotalAmount) AS Revenue_Loss
FROM Orders o
INNER JOIN Paints p USING (ColorID)
INNER JOIN Suppliers s USING (SupplierID)
WHERE o.Status = 'Cancelled'
GROUP BY s.SupplierName, s.Rating
ORDER BY Revenue_Loss DESC;
```
Result:

| SupplierName          | Rating | Total_Cancelled_Orders | Revenue_Loss |
| --------------------- | -----: | ---------------------: | -----------: |
| PrimeColor Industries |    4.6 |                     12 |      ₹87,850 |
| NovaChem Industries   |    4.4 |                     12 |      ₹79,650 |
| HueCraft Materials    |    4.0 |                      8 |      ₹69,600 |
| ChromaBase Ltd        |    4.5 |                      8 |      ₹69,100 |
| PaintBase Solutions   |    4.7 |                      8 |      ₹68,900 |
| TruePigment Corp      |    4.3 |                      8 |      ₹59,400 |
| SpectraChem Supplies  |    4.2 |                      8 |      ₹57,400 |
| ColorCraft Materials  |    4.1 |                      8 |      ₹43,950 |
| TintBase Solutions    |    4.8 |                      7 |      ₹38,850 |
| PigmentPro Ltd.       |    4.6 |                      4 |      ₹36,850 |
| ColorBase Materials   |    4.2 |                      2 |      ₹28,800 |
| HueBase Corp.         |    4.0 |                      6 |      ₹27,550 |
| PrimeChem Solutions   |    4.8 |                      5 |      ₹26,800 |
| RawPigment Industries |    4.5 |                      1 |       ₹8,700 |
| ChemCoat Supplies     |    4.3 |                      1 |       ₹4,950 |

---

### Observations

- PrimeColor Industries generated the highest cancellation-related revenue loss (₹87,850).
- NovaChem Industries recorded the second-highest revenue loss (₹79,650).
- Several suppliers with strong revenue performance also experienced significant cancellation losses.
- Supplier ratings showed little relationship with cancellation performance.

---

### Business Insights

- Revenue generation and cancellation risk often coexist within the same supplier relationships.
- Supplier ratings alone are insufficient indicators of cancellation performance.
- Product-specific issues may have a stronger impact on cancellations than supplier reputation.

---

### Recommendations
- Monitor supplier performance using both revenue and cancellation metrics.
- Investigate products associated with recurring cancellations.
- Establish supplier-level performance dashboards.

---

## Supplier-wise Cancellation Complaint Analysis

### Business Question

Which suppliers receive the highest complaint volumes?

---

### SQL Query & Output

```sql
SELECT s.SupplierName, COUNT(*) AS Complaint_Count
FROM Complaints c
INNER JOIN Orders o USING (OrderID)
INNER JOIN Paints p USING (ColorID)
INNER JOIN Suppliers s USING (SupplierID)
GROUP BY s.SupplierName
ORDER BY Complaint_Count DESC;
```
Result:

| SupplierName          | Complaint_Count |
| --------------------- | --------------: |
| RawPigment Industries |               6 |
| ColorBase Materials   |               6 |
| PrimeChem Solutions   |               5 |
| HueBase Corp.         |               3 |

---

### Observations

- RawPigment Industries and ColorBase Materials recorded the highest complaint counts (6 complaints each).
- PrimeChem Solutions followed with 5 complaints.
- Suppliers generating the highest complaints were not necessarily the same suppliers generating the highest revenue.

---

### Business Insights

- Complaint activity appears concentrated among a small subset of suppliers.
- High complaint volumes do not necessarily correspond with high cancellation-related losses.
- Customer dissatisfaction may be linked to specific products supplied rather than overall supplier performance.

---

### Recommendations

- Review products sourced from suppliers with recurring complaints.
- Implement supplier quality reviews where complaint volumes remain elevated.
- Track complaint trends alongside revenue and cancellation performance.

---

## Root Cause Analysis – Distemper Products

### Business Question

Why does the Distemper category experience the highest cancellation-related revenue loss?

---

### SQL Query & Output

```sql
SELECT s.SupplierName, COUNT(*) AS Total_Cancelled_Orders
FROM Orders o
INNER JOIN Paints p USING (ColorID)
INNER JOIN Suppliers s USING (SupplierID)
WHERE o.Status = 'Cancelled'
AND p.Type = 'Distemper'
GROUP BY s.SupplierName
ORDER BY Total_Cancelled_Orders DESC;
```
Result:

| SupplierName        | Total_Cancelled_Orders |
| ------------------- | ---------------------: |
| NovaChem Industries |                      8 |
| TintBase Solutions  |                      4 |
| HueCraft Materials  |                      4 |
| PrimeChem Solutions |                      2 |
| ColorBase Materials |                      1 |
| HueBase Corp.       |                      1 |

```sql
SELECT s.SupplierName, COUNT(*) AS Distemper_Count
FROM Paints p
INNER JOIN Suppliers s USING (SupplierID)
WHERE s.SupplierName = 'NovaChem Industries'
AND p.Type = 'Distemper'
GROUP BY s.SupplierName;
```
Result:
| SupplierName        | Distemper_Count |
| ------------------- | --------------: |
| NovaChem Industries |               3 |

```sql
SELECT p.ColorName, COUNT(*) AS Cancel_Count
FROM Orders o
INNER JOIN Paints p USING (ColorID)
INNER JOIN Suppliers s USING (SupplierID)
WHERE s.SupplierName = 'NovaChem Industries'
AND p.Type = 'Distemper'
AND o.Status = 'Cancelled'
GROUP BY p.ColorName;
```
Result:
| ColorName   | Cancel_Count |
| ----------- | -----------: |
| Sandy Beige |            4 |
| Storm Grey  |            4 |

```sql
SELECT p.ColorName, COUNT(*) AS Total_Count
FROM Orders o
INNER JOIN Paints p USING (ColorID)
WHERE o.Status != 'Cancelled'
AND p.ColorName IN ('Sandy Beige','Storm Grey')
GROUP BY p.ColorName;
```
Result:

| Result               |
| -------------------- |
| Empty set (0.00 sec) |

---

### Observations

- Distemper generated the highest cancellation-related revenue loss (₹1.38 lakh).
- NovaChem Industries accounted for 8 Distemper cancellations, the highest among all suppliers.
- Sandy Beige and Storm Grey each recorded 4 cancelled orders.
- Neither Sandy Beige nor Storm Grey recorded a single successful order.

---

### Business Insights

- A significant portion of Distemper-related revenue loss is concentrated within a small number of products.
- Sandy Beige and Storm Grey exhibit a 100% cancellation rate, indicating complete failure to convert into successful sales.
- The concentration of cancellations suggests a product-specific issue rather than a category-wide demand problem.

---

### Recommendations

- Review demand patterns and customer feedback for Sandy Beige and Storm Grey.
- Investigate whether pricing, quality, inventory availability, or product positioning contributed to repeated cancellations.
- Consider reducing inventory exposure until root causes are identified.

---

## Root Cause Analysis – Metallic Finishes

### Business Question

Why do Metallic finishes generate significant cancellation-related revenue loss?

---

### SQL Query & Output
 
```sql
SELECT s.SupplierName, COUNT(*) AS Total_Cancelled_Orders
FROM Orders o
INNER JOIN Paints p USING (ColorID)
INNER JOIN Suppliers s USING (SupplierID)
WHERE o.Status = 'Cancelled' AND p.Finish = 'Metallic'
GROUP BY s.SupplierName
ORDER BY Total_Cancelled_Orders DESC;
```
Result:
| SupplierName          | Total_Cancelled_Orders |
| --------------------- | ---------------------: |
| ChromaBase Ltd        |                      4 |
| NovaChem Industries   |                      4 |
| PrimeColor Industries |                      4 |
| ColorBase Materials   |                      2 |
| PigmentPro Ltd.       |                      1 |

```sql
SELECT p.ColorName, COUNT(*) AS Cancelled_Count
FROM Orders o
INNER JOIN Paints p USING(ColorID)
INNER JOIN Suppliers s USING(SupplierID)
WHERE o.Status='Cancelled'
AND p.Finish='Metallic'
AND s.SupplierName='NovaChem Industries'
GROUP BY p.ColorName
ORDER BY Cancelled_Count DESC;
```
Result:

| ColorName    | Cancelled_Count |
| ------------ | --------------: |
| Bronze Ochre |               4 |

```sql
SELECT p.ColorName, s.SupplierName,  COUNT(*) AS Cancelled_Count
FROM Orders o
INNER JOIN Paints p USING(ColorID)
INNER JOIN Suppliers s USING(SupplierID)
WHERE o.Status='Cancelled'
AND p.Finish='Metallic'
AND s.SupplierName IN ('ChromaBase Ltd', 'PrimeColor Industries')
GROUP BY p.ColorName, s.SupplierName, o.Status
ORDER BY Cancelled_Count DESC;
```
Result:

| ColorName    | SupplierName          | Cancelled_Count |
| ------------ | --------------------- | --------------: |
| Silver Mist  | ChromaBase Ltd        |               4 |
| Antique Gold | PrimeColor Industries |               4 |

---

### Observations

- Metallic finishes generated nearly ₹4.94 lakh in revenue.
- Metallic finishes also contributed ₹1.34 lakh in cancellation-related losses.
- Bronze Ochre, Silver Mist, and Antique Gold each recorded 4 cancelled orders.
- These products generated revenue losses without recording successful conversions.

---

### Business Insights

- Metallic finishes represent a premium revenue segment with elevated cancellation risk.
- A small group of Metallic colors accounts for a significant share of lost revenue.
- Premium pricing may increase customer sensitivity during the purchase process.


---

### Recommendations

- Review pricing and order confirmation processes for Metallic products.
- Monitor cancellation trends for premium paint categories.
- Evaluate customer expectations and product positioning.

---

## Product Conversion Analysis

### Business Question

Which paint colors demonstrate successful conversion and which experience complete cancellation?

---

### SQL Query & Output

```sql
SELECT p.ColorName, p.Type, p.Finish, COUNT(*) AS Cancelled_Orders, SUM(o.TotalAmount) AS Revenue_Loss
FROM Orders o
INNER JOIN Paints p USING (ColorID)
WHERE o.Status = 'Cancelled' AND p.ColorName NOT IN (
SELECT p.ColorName FROM Paints p
INNER JOIN Orders o USING (ColorID)
WHERE o.Status != 'Cancelled'
)
GROUP BY p.ColorName, p.Type, p.Finish
HAVING Cancelled_Orders >= 4
ORDER BY Revenue_Loss DESC, Cancelled_Orders DESC;
```
Result:

100% Cancellation Rate Paint Colors

| ColorName     | Type         | Finish   | Cancelled_Orders | Revenue_Loss |
| ------------- | ------------ | -------- | ---------------: | -----------: |
| Antique Gold  | Emulsion     | Metallic |                4 |      ₹41,400 |
| Earthy Ochre  | Enamel       | Satin    |                4 |      ₹40,800 |
| Mocha Brown   | Primer       | Satin    |                4 |      ₹40,000 |
| Frosty White  | Enamel       | Eggshell |                4 |      ₹39,100 |
| Sky Lavender  | Enamel       | Glossy   |                4 |      ₹36,400 |
| Honey Beige   | Distemper    | Eggshell |                4 |      ₹36,000 |
| Dusty Teal    | Emulsion     | Satin    |                4 |      ₹33,600 |
| Silver Mist   | Emulsion     | Metallic |                4 |      ₹30,000 |
| Volcano Red   | Weatherproof | Textured |                4 |      ₹28,900 |
| Teal Depth    | Anti-Fungal  | Glossy   |                4 |      ₹28,900 |
| Bronze Ochre  | Interior     | Metallic |                4 |      ₹28,600 |
| Sandy Beige   | Distemper    | Eggshell |                4 |      ₹26,400 |
| Storm Grey    | Distemper    | Matte    |                4 |      ₹24,650 |
| Hazel Brown   | Interior     | Satin    |                4 |      ₹22,950 |
| Brick Orange  | Distemper    | Textured |                4 |      ₹21,750 |
| Glacier Blue  | Weatherproof | Glossy   |                4 |      ₹21,000 |
| Seafoam Green | Primer       | Glossy   |                4 |      ₹21,000 |
| Burnt Umber   | Anti-Fungal  | Matte    |                4 |      ₹18,600 |
| Ocean Mist    | Anti-Fungal  | Eggshell |                4 |      ₹17,550 |

```sql
SELECT p.ColorName, COUNT(*) AS Total_Orders, SUM(o.TotalAmount) AS Revenue_Generated
FROM Orders o
INNER JOIN Paints p USING (ColorID)
WHERE o.Status != 'Cancelled' AND p.ColorName IN (
SELECT p.ColorName
FROM Paints p
INNER JOIN Orders o USING (ColorID)
WHERE o.Status = 'Cancelled'
)
GROUP BY p.ColorName
ORDER BY Revenue_Generated DESC, Total_Orders DESC;
```
Result:

Mixed Performance Paint Colors (Both Successful and Cancelled Orders)

| ColorName      | Total_Orders | Revenue_Generated |
| -------------- | -----------: | ----------------: |
| Pearl White    |            1 |           ₹16,200 |
| Olive Green    |            1 |           ₹15,000 |
| Coral Pink     |            2 |           ₹14,000 |
| Charcoal Grey  |            1 |           ₹11,550 |
| Copper Brown   |            1 |           ₹10,500 |
| Snow White     |            1 |            ₹8,800 |
| Tan Brown      |            1 |            ₹6,000 |
| Royal Purple   |            1 |            ₹5,400 |
| Turquoise      |            1 |            ₹4,800 |
| Steel Blue     |            1 |            ₹4,200 |
| Champagne Gold |            1 |            ₹3,800 |
| Ash Grey       |            1 |            ₹2,900 |

```sql
SELECT p.ColorName, p.Type, p.Finish, COUNT(*) AS Total_Orders, SUM(o.TotalAmount) AS Revenue_Generated
FROM Orders o
INNER JOIN Paints p USING (ColorID)
WHERE o.Status != 'Cancelled' AND p.ColorName NOT IN (
SELECT p.ColorName FROM Paints p
INNER JOIN Orders o USING (ColorID)
WHERE o.Status = 'Cancelled'
)
GROUP BY p.ColorName, p.Type, p.Finish
ORDER BY Revenue_Generated DESC, Total_Orders DESC
LIMIT 10;
```
Result:
Top 10 Successful Paint Colors (0% Cancellation Rate)

| ColorName       | Type         | Finish   | Total_Orders | Revenue_Generated |
| --------------- | ------------ | -------- | -----------: | ----------------: |
| Rosewood Brown  | Interior     | Metallic |            4 |           ₹56,700 |
| Golden Sand     | Enamel       | Metallic |            4 |           ₹55,000 |
| Vermillion Red  | Distemper    | Textured |            4 |           ₹52,200 |
| Walnut Brown    | Distemper    | Satin    |            4 |           ₹49,600 |
| Sapphire Blue   | Emulsion     | Glossy   |            4 |           ₹49,000 |
| Ivory Gold      | Interior     | Metallic |            4 |           ₹48,300 |
| Peacock Green   | Enamel       | Satin    |            4 |           ₹47,250 |
| Volcanic Black  | Weatherproof | Textured |            4 |           ₹46,000 |
| Plum Purple     | Interior     | Matte    |            4 |           ₹45,000 |
| Periwinkle Blue | Emulsion     | Glossy   |            4 |           ₹45,000 |

---

### Observations

- Product performance can be classified into three categories: 100% cancelled products, mixed-performance products, and 100% successful products.
- A group of products, including Antique Gold, Silver Mist, Sandy Beige, and Storm Grey, recorded a 100% cancellation rate, generating revenue loss without producing any successful sales.
- A smaller group of products, including Pearl White, Olive Green, Coral Pink, and Charcoal Grey, experienced both successful and cancelled orders, indicating partial customer acceptance.
- The majority of successful products generated revenue without experiencing any cancellations, demonstrating strong customer demand and consistent order completion.
- Several high-performing products such as Rosewood Brown, Golden Sand, Vermillion Red, and Sapphire Blue generated substantial revenue while maintaining a perfect conversion record.

---

### Business Insights

- Product-level performance varies significantly across the paint portfolio, highlighting the importance of analyzing individual colors rather than relying solely on product categories.
- Products with a 100% cancellation rate represent direct revenue leakage and may indicate issues related to product demand, pricing, customer preferences, or order fulfillment.
- Mixed-performance products demonstrate that customer demand exists, but certain factors are preventing consistent conversion into revenue.
- High-conversion products represent the strongest-performing inventory and contribute reliable revenue with minimal operational risk.
- Product conversion analysis provides a clearer picture of product health than revenue analysis alone, as some products generate losses despite receiving customer orders.

---

### Recommendations

- Investigate products with a 100% cancellation rate to identify the underlying causes of customer drop-off and consider discontinuation if issues persist.
- Conduct targeted analysis on mixed-performance products to determine whether pricing, availability, delivery timelines, or customer expectations are driving cancellations.
- Prioritize inventory planning and promotional efforts around high-conversion products that consistently generate revenue without cancellations.
- Introduce product-level conversion tracking as a regular KPI to identify underperforming products before they significantly impact revenue.
- Use conversion performance alongside revenue and inventory metrics when making future product assortment and procurement decisions.

---

### Key Finding

Product conversion behavior varies significantly across individual paint colors. While several products consistently generate revenue without cancellations, a smaller group experiences complete order failure, resulting in avoidable revenue loss. Identifying and addressing these low-conversion products presents a clear opportunity to improve revenue realization and inventory efficiency

---

## Stock vs Demand Analysis

### Business Question

Are inventory levels aligned with actual product demand?

---

### SQL Query & Output

```sql
SELECT SUM(StockAvailable) AS Total_Stocks
FROM Inventory;
```
Result:
| Total_Stocks |
| ------------ |
|        4,318 |

```sql
SELECT SUM(p.Price * i.StockAvailable) AS Inventory_Value
FROM Inventory i
INNER JOIN Paints p USING (ColorID);
```
Result:
| Inventory_Value |
| --------------- |
|      ₹63,02,650 |

```sql
SELECT p.Type, SUM(i.StockAvailable) AS Available_Stocks
FROM Inventory i
INNER JOIN Paints p USING (ColorID)
GROUP BY p.Type;
```
Result:

| Type         | Available_Stocks |
| ------------ | ---------------: |
| Distemper    |              712 |
| Primer       |              634 |
| Interior     |              615 |
| Enamel       |              610 |
| Weatherproof |              545 |
| Emulsion     |              544 |
| Anti-Fungal  |              480 |
| Exterior     |              178 |

```sql
SELECT p.Finish, SUM(i.StockAvailable) AS Total_Stocks
FROM Inventory i
INNER JOIN Paints p USING (ColorID)
GROUP BY p.Finish
ORDER BY Total_Stocks DESC;
```
Result:

| Finish   | Total_Stocks |
| -------- | -----------: |
| Eggshell |        1,099 |
| Glossy   |        1,045 |
| Satin    |          938 |
| Matte    |          754 |
| Textured |          259 |
| Metallic |          223 |

---

### Observations

- TintTech currently holds 4,318 units of inventory.
- Total inventory value is approximately ₹63.03 lakh.
- Distemper maintains the highest stock level despite generating the highest cancellation-related revenue loss.
- Exterior paints maintain the lowest inventory levels and lowest revenue contribution.
- Metallic finishes generate strong revenue despite relatively limited inventory levels.

---

### Business Insights

- Distemper products appear overstocked relative to realized demand.
- Inventory allocation may not fully reflect actual product performance.
- Significant working capital is tied up in inventory, making stock optimization important.

---

### Recommendations

- Reduce exposure to products with persistent cancellation issues.
- Align future procurement decisions with realized demand patterns.
- Prioritize inventory investment in high-conversion product categories.
- Establish periodic stock-versus-demand reviews to improve inventory efficiency.
