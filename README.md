# 🧾 Auditor Independence & Entity Relationship Analysis

## 📌 Project Overview
This project analyzes corporate ownership structures to identify **auditor independence risks**.  
It simulates real-world audit compliance scenarios by detecting cases where the same auditor is assigned to multiple related entities.

The project is implemented in two stages:
- **Level 1 Analysis** → Basic parent-child relationship grouping  
- **Advanced Analysis** → Ultimate parent (hierarchical) grouping  

---

## 🎯 Objectives
- Understand entity relationships (parent, subsidiary)
- Group companies based on ownership structure
- Detect auditor independence violations
- Improve data accuracy by eliminating false positives
- Simulate real-world audit risk analysis

---

## 📂 Project Structure
📁 Auditor-Independence-Analysis
│
├── 📄 level_1_analysis.ipynb # Basic grouping (1-level hierarchy)
├── 📄 ultimate_parent_analysis.ipynb # Advanced grouping (multi-level hierarchy)
├── 📄 companies.csv # Dataset (100 entities)
└── 📄 README.md # Project documentation


---

## ⚙️ Tech Stack
- Python  
- Pandas  
- Jupyter Notebook  

---

## 🧠 Key Concepts Used
- Data Cleaning & Preprocessing  
- Entity Relationship Mapping  
- Hierarchical Data Traversal  
- Grouping & Aggregation  
- Risk Detection Logic  

---

## 🔍 Approach

### 🔹 Level 1 Analysis (Basic)
- Group companies using **direct parent relationships**
- Identify cases where:
  > Same auditor is assigned to multiple companies within a group

⚠️ Limitation:
- Only handles **one-level hierarchy**
- Can produce inaccurate grouping

---

### 🔹 Advanced Analysis (Ultimate Parent)
- Implemented **recursive logic** to trace each company to its **ultimate parent**
- Ensures all related entities are grouped correctly

✔ Handles:
- Multi-level ownership structures  
- Deep hierarchies  
- Circular dependency protection  

---

## 🚨 Risk Detection Logic

```python
risk = df.groupby(['group', 'auditor']).size().reset_index(name='count')
risk = risk[risk['count'] > 1]
