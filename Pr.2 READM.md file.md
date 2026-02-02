
# Power BI Data Model – Star Schema with Returns Fact

## 📌 Project Overview
This project demonstrates **Power BI data modeling best practices** using a **Star Schema** design.  
The model uses **Sales_Fact** as the central fact table and includes **Returns_Fact** to showcase advanced relationship handling such as inactive relationships, filter direction, and ambiguity resolution.

---

## 🧱 Schema Design

### ⭐ Star Schema
- **Central Fact Table**: `Sales_Fact`
- **Dimension Tables**:
  - `Date_Dim`
  - `Product_Dim`
  - `Customer_Dim`
  - `Region_Dim`

All dimension tables are connected to `Sales_Fact` using **1:Many** relationships.

---

## 🔁 Returns_Fact Modeling

`Returns_Fact` is modeled as a **second Fact Table**.

### Why a Second Fact?
- Sales and Returns represent **different business processes**
- Allows accurate reporting and cleaner DAX
- Avoids unnecessary snowflake complexity

`Returns_Fact` shares the same dimensions:
- Date
- Product
- Customer
- Region

---

## 🔗 Relationship Cardinality

| Relationship Type | Usage |
|------------------|-------|
| 1 : Many         | Dimension → Fact |
| Many : 1         | Fact → Dimension |
| 1 : 1            | Rare (used only when keys are unique) |

---

## 🔀 Cross Filter Direction

- Default: **Single Direction**
- Bidirectional filters:
  - Enabled **only where justified**
  - Avoided to prevent filter ambiguity and performance issues

---

## 🚫 Inactive Relationships

Inactive relationships are used in scenarios such as:
- Order Date vs Return Date

Example DAX using inactive relationship:

```DAX
Returned Sales =
CALCULATE(
    SUM(Returns_Fact[ReturnAmount]),
    USERELATIONSHIP(Returns_Fact[ReturnDate], Date_Dim[Date])
)
```

---

## ⚠️ Filter Ambiguity Handling

To resolve ambiguity:
- Avoid Fact-to-Fact direct relationships
- Prefer single-direction filters
- Use DAX instead of bidirectional relationships

---

## 🎨 Data Model Enhancements

### Data Formatting
- Currency → SalesAmount, ReturnAmount
- Whole Number → Quantity
- Date → Date columns

### Data Categories
- City → City
- Country → Country
- ProductName → Product

---

## 🧭 Hierarchies

### 📅 Date Hierarchy (`Date_Dim`)
```
Year > Quarter > Month > Date
```

### 🌍 Region Hierarchy (`Region_Dim`)
```
Country > State > City
```

Used for drill-down and better report navigation.

---

## ✅ Key Outcomes
- Optimized Star Schema design
- Clean and scalable Power BI data model
- Improved performance and usability
- Industry-aligned best practices

---

## 📂 File
- Power BI File: `Pr. 2 Data Modeler.pbix`

---

**Author:** harijan kajal  
**Tool:** Power BI Desktop
