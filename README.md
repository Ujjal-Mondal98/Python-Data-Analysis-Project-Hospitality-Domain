# Hospitality Data Analysis Project (Python)

## 📌 Project Overview
This repository contains an end-to-end **Python Data Analysis Project in the Hospitality Domain**.  
The project demonstrates how a Data Analyst approaches real-world data — from exploration to insight generation — with a strong focus on **business understanding and problem-solving**, not just charts.

---

## 🧩 Business Problem
Hospitality businesses generate large volumes of booking data across hotels, room categories, dates, and booking platforms.  
Raw data is often inconsistent and does not directly answer business questions.

**Objectives:**
- Understand booking behavior and demand patterns  
- Analyze occupancy and capacity utilization  
- Evaluate booking platform performance  
- Identify data quality issues  
- Convert raw data into actionable business insights  

---

## 📂 Datasets Used
The project uses **five CSV files**:
- `dim_date.csv` – Date-related information  
- `dim_hotels.csv` – Hotel details  
- `dim_rooms.csv` – Room category & class mapping  
- `fact_bookings.csv` – Booking-level transactional data  
- `fact_aggregated_bookings.csv` – Aggregated booking & capacity data  

---

## ⚙️ Tools & Libraries
- Python  
- Pandas  
- Matplotlib  
- Jupyter Notebook  

---

## 🔍 Data Import & Exploration
- Loaded datasets using `read_csv()`  
- Explored data using `head()`, `shape()`, `info()`  
- Generated statistics using `describe()`  
- Analyzed categorical data using `value_counts()`  

This step helped identify missing values, invalid records, and overall data distribution.

---

## 🧹 Data Cleaning & Transformation
- Identified and filtered records with zero or negative guest counts  
- Checked cases where successful bookings exceeded capacity  
- Handled inconsistent and invalid data  
- Created derived metrics such as **occupancy percentage**  

---

## 🔗 Data Joining & Aggregation
- Used `merge()` to join fact and dimension tables  
- Converted room codes (RT1, RT2, etc.) into meaningful room classes (Standard, Premium, Elite)  
- Applied `groupby()` with aggregation functions like `mean()`, `sum()`, and `count()`  

This enabled room-wise, hotel-wise, and platform-wise analysis.

---

## 📊 Visualization
- Bar charts to compare booking platforms and occupancy rates  
- Pie charts to analyze booking platform contribution  

Visualizations were used only to support insights, not for decoration.

---

## 📈 Insights & Business Questions Answered
The project answers **7 key business questions**, including:
1. Average occupancy rate by room category  
2. Properties with the highest capacity  
3. Overbooking risk identification  
4. Booking platform performance comparison  
5. Guest behavior and booking trends  
6. Revenue generated vs revenue realized  
7. Data quality and anomaly detection  

Each insight follows:
**Question → Analysis → Insight → Business Interpretation**

---

## 🧠 Key Learnings
- Data analytics is about **decision-making**, not tools  
- Business context is critical for meaningful insights  
- Clean data leads to reliable analysis  
- Clear presentation improves impact  

---

## 🎥 Project Walkthrough ([YouTube](https://www.youtube.com/watch?v=kCzURC6_trc))
## 🎥 Project Walkthrough ([Google Drive](https://drive.google.com/file/d/1nRY5nicQqPo9TsBF4UcveG1Hn0M0xGIo/view?usp=drive_link))
---
## 🔗 Connect With Me
- **LinkedIn:** _Add your LinkedIn post or profile link here_  
- **Gmail:** ujjalmondal.business@gmail.com

---

## 🚀 Conclusion
This project showcases a complete Python data analysis workflow — from raw data to actionable business insights — suitable for portfolios, interviews, and real-world analytics use cases.

---

## 📎 Author
**Ujjal Mondal**  
Data Analyst | Python | SQL | Power BI | Business Analytics
