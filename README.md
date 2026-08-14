# DAX Sales Analytics Case Study

A practical Power BI and DAX case study focused on solving common sales analytics problems using measures, filter context, time intelligence, ranking, and advanced calculations.

## 📌 Objective

The goal of this case study is to analyze sales data using DAX and demonstrate how different DAX functions can be applied to real-world business questions.

## 📂 Dataset

The case study contains two related tables:

### Sales

* `SalesID`
* `OrderDate`
* `ProductID`
* `Quantity`
* `SalesAmount`

### Products

* `ProductID`
* `ProductName`
* `Category`
* `Price`

**Relationship:**
`Sales[ProductID]` → `Products[ProductID]`

## 🧠 Topics Covered

* Basic aggregation
* `SUMX()`
* `MAXX()`
* `AVERAGEX()`
* `COUNTROWS()`
* `FILTER()`
* `CALCULATE()`
* `ALL()`
* `KEEPFILTERS()`
* `ALLEXCEPT()`
* `TOTALYTD()`
* `DATEADD()`
* `RANKX()`
* `DIVIDE()`
* Variables using `VAR`
* Filter context
* Time intelligence
* Product ranking
* Grand-total calculations
* Unsold product identification

## 📊 Business Questions

The case study contains **15 DAX business questions**, covering:

1. Total revenue
2. Maximum transaction quantity
3. Average transaction revenue
4. Unique products sold
5. Electronics revenue
6. Revenue ignoring category filters
7. Furniture revenue with filter intersection
8. YTD revenue
9. Previous-year revenue
10. True total cost using catalog price
11. Dynamic revenue performance classification
12. Product revenue ranking
13. Percentage of grand total
14. Unsold products
15. YTD revenue growth

## 🛠️ Tools Used

* **Power BI**
* **DAX**
* Sales and product datasets

## 📁 Repository Structure

```text
dax-sales-analytics-case-study/
│
├── README.md
├── DAX_Sales_Analytics_Case_Study_Questions.md
├── DAX_Sales_Analytics_Case_Study_Solutions.md
└── DAX_Sales_Analytics_Case_Study_Dataset.xlsx
```

## 🎯 Key Learning Outcomes

This case study demonstrates practical understanding of:

* Writing reusable DAX measures
* Working with row context and filter context
* Controlling filters using `ALL()` and `KEEPFILTERS()`
* Performing time-intelligence calculations
* Creating dynamic business metrics
* Ranking products based on revenue
* Comparing current and previous-year performance
* Calculating values using related tables
* Identifying products with no sales activity

## 👤 Author

**Emmanuel Thomas**

Data Analytics | SQL | Power BI | DAX | Python
