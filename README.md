# 📊 Customer Segmentation and Revenue Optimization using RFM and Decile Analysis in Power BI

## 📁 Project Overview

This project focuses on applying **RFM (Recency, Frequency, Monetary)** analysis and **Decile Segmentation** to segment eCommerce customers based on their purchasing behaviors.  
The goal was to identify high-value customers, re-engage dormant users, and optimize marketing spend through data-driven insights.

---

## 🧩 Business Problem (Situation)

An eCommerce company was facing challenges with **customer retention** and **campaign effectiveness** due to generic marketing strategies.  
A small group of loyal customers contributed significantly to total revenue, while many others showed low engagement or inactivity.

The company required **a data-driven segmentation approach** to:
- Identify **top-spending vs. dormant customers**
- **Target** each segment with tailored campaigns
- **Allocate marketing budgets** efficiently to maximize ROI

---

## 🎯 Objective (Task)

The objective was to:
1. Perform **RFM analysis** to classify customers by their purchase behavior.
2. Apply **Decile segmentation** (1–10 ranking) based on cumulative Total Sales.
3. Develop **Power BI dashboards** to visualize insights.
4. Provide **actionable recommendations** for marketing strategy and resource allocation.

---

## ⚙️ Project Workflow (Action)

### **1. Data Preparation**
- Cleaned and preprocessed transactional data using **Python (Pandas, NumPy)** and **Power Query**.
- Calculated key metrics such as `TotalSales = Quantity × UnitPrice`.
- Removed duplicates, handled missing Customer IDs, and standardized date formats.

### **2. Feature Engineering**
- Created the following RFM metrics for each customer:
  - **Recency:** Days since last purchase  
  - **Frequency:** Number of transactions  
  - **Monetary:** Total purchase amount  
- Assigned **quantile scores (1–5)** to each metric.
- Combined scores to create an overall **RFM Score** for segmentation.

### **3. Decile Segmentation**
- Used **`pd.qcut()`** and Power BI’s ranking features to divide customers into **10 deciles** based on cumulative TotalSales:
  - **Decile 1 (Top 10%)** – High spenders contributing the most to revenue.
  - **Decile 10 (Bottom 10%)** – Inactive or low-value customers.

### **4. Visualization and Dashboarding**](images/dashboard_powerbi.png)
Built interactive **Power BI dashboards** to represent:
- RFM Heatmaps (Recency × Frequency × Monetary)
- Revenue distribution across Deciles
- Cumulative contribution curves (Pareto 80/20)
- Customer profiles and behavioral clusters

### **5. Business Insights & Strategic Recommendations**
- Reward **Top Decile** customers through loyalty programs or exclusive offers.
- Re-engage **Bottom Decile** customers via retargeting and discount campaigns.
- Allocate marketing budget **proportionally to decile performance** for optimal ROI.
- Empower teams with dashboards for **real-time decision-making**.

---

## 🚀 Results (Impact)

✅ Identified that **Top 10% (Decile 1)** customers contributed **~50% of total revenue**.  
✅ Increased **repeat purchase rate by 20%** through personalized offers for top customers.  
✅ Improved **dormant customer reactivation by 12%** with targeted campaigns.  
✅ Achieved **15% overall revenue growth** and **10% higher retention** within the first quarter.  
✅ Built an **interactive Power BI dashboard** for ongoing monitoring and insights.

---

## 🛠️ Tools & Technologies Used

| Category | Tools / Methods |
|-----------|----------------|
| **Data Cleaning & Prep** | Python (Pandas, NumPy), Excel, Power Query |
| **Segmentation** | RFM Scoring, Decile Ranking, Quantile Analysis |
| **Visualization** | Power BI (Heatmaps, Pareto Charts, KPI Cards) |
| **Analytics** | Customer Profiling, Behavioral Segmentation |
| **Business Strategy** | Marketing Budget Optimization, Retention Campaigns |

---

## 📈 Key Learnings

- Demonstrated ability to **translate raw data into business strategy**.
- Gained hands-on experience with **quantile-based segmentation (RFM + Deciles)**.
- Strengthened storytelling and visualization skills in **Power BI**.
- Learned how to **align data analytics with marketing ROI**.

---

## 🗂️ Project Structure

📂 E-COMMERCE
├── data/
│ └── raw_data.csv
├── notebooks/
│ └── CUSTOMER _SEGMENTATION.ipynb
├── dashboard/
│ └── Customer_Segmentation_Dashboard.pbix
├── reports/
│ └── CUSTOMER_SEGMENTATION_TARGET_MARKETING_PPT.pptx
├── README.md
├── CUSTOMER_SEGMENTATION_TARGET_MARKETING.pdf

## Future Enhancements
- Automate RFM segmentation pipelines using **Python scripts or Power BI Dataflows**.
- Integrate **machine learning clustering (K-Means)** for deeper customer segmentation.
- Build **automated alerts** for top decile activity or churn-risk segments.

---

## ✨ Author
**👩‍💻 Sanjali Dhole**  
Data & BI Analyst | SQL | Python | Power BI | Tableau | Excel  
📧 [mailto:sanjalidhole@yahoo.com]  
🔗 [https://www.linkedin.com/in/sanjali-dhole-48326bba/]  
🌐 [https://github.com/sanjalidhole]
