

## 🧾 Power BI Sales Performance Dashboard

### 📊 **Project Overview**

This project analyzes company sales data to uncover key insights into business performance across regions, products, and time.
The analysis was done using **Microsoft Power BI**, following the complete data workflow — **data cleaning**, **modelling**, **DAX calculations**, and **interactive visualization**.
The goal is to help decision-makers understand revenue drivers, profit trends, and customer behavior.

---

The dataset contains sales records with attributes such as:

* **Order Date**
* **Customer Name**
* **Region / Country**
* **Product Category / Sub-Category**
* **Sales Amount**
* **Profit**
* **Quantity Sold**
* **Discount**

---

### ⚙️ **Steps in the Project**

1. **Data Cleaning & Transformation:**

   * Removed duplicates and nulls.
   * Standardized column names and corrected data types.
   * Added calculated columns for profit margin and order month/year.

2. **Data Modeling:**

   * Designed a star schema model linking `Sales`, `Products`, `Customers`, and `Calendar` tables.
   * Established one-to-many relationships to enable accurate aggregation and filtering.

3. **DAX Calculations:**
   Key measures include:

   * `Total Sales = SUM(Sales[Sales Amount])`
   * `Total Profit = SUM(Sales[Profit])`
   * `Profit Margin = [Total Profit] / [Total Sales]`
   * `Sales YTD`, `Sales PY`, and `YoY Growth` using time intelligence functions.

4. **Dashboard Development:**

   * Created visuals for overall performance, category trends, and regional insights.
   * Used slicers for interactivity by year, region, and category.
   * Designed a modern, minimal, and intuitive layout.

---

### 💡 **Key Insights**

<img width="821" height="413" alt="image" src="https://github.com/user-attachments/assets/6cc37c14-2f94-4e7d-8024-5802ad8bbeb8" />


Here’s a summary of the findings derived from the dashboard analysis:

#### 1️⃣ **Overall Performance**

* The company achieved **steady growth in total sales** over time, with noticeable peaks during the last quarter of the year.
* **Profit margins remained consistent**, indicating a healthy balance between cost and revenue.

#### 2️⃣ **Top-Performing Categories**

* **Technology** and **Office Supplies** contributed the highest share of sales.
* **Furniture** showed strong revenue but lower profit margins — suggesting higher costs or discounts.

#### 3️⃣ **Regional Analysis**

* The **West region** led in both sales and profit, while the **South** region recorded relatively lower profit margins.
* Opportunities exist to **improve performance in underperforming regions** through targeted marketing or distribution optimization.

#### 4️⃣ **Customer Insights**

* A small percentage of customers contributed a large share of total sales — a **classic 80/20 distribution** (Pareto effect).
* Building loyalty programs around high-value customers could drive additional revenue.

#### 5️⃣ **Time-Based Trends**

* Monthly sales trends reveal **seasonal spikes in Q4**, possibly linked to holiday campaigns or end-of-year procurement.
* Monitoring this pattern could help in **inventory planning and demand forecasting**.

#### 6️⃣ **Profitability**

* Despite high sales volume in certain sub-categories (e.g., Chairs, Storage), profit margins were lower — indicating potential **pricing or cost issues**.
* Categories like **Phones and Accessories** delivered **high profit-to-sales ratios**, making them key profit drivers.

---

### 🧠 **Business Recommendations**

* Focus marketing and inventory efforts on **high-profit categories** like Technology.
* Review **discount strategies** in Furniture to prevent margin erosion.
* **Expand operations in high-performing regions** while improving efficiency in lagging ones.
* Strengthen **customer retention programs** targeting top clients.
* Leverage **seasonal trends** for campaign timing and stock management.

---

### 🧰 **Tools & Skills Used**

* **Power BI Desktop**
* **Power Query** for data cleaning and transformation
* **DAX** for custom metrics
* **Data Modelling (Star Schema)**
* **Dashboard Design & Data Storytelling**

---

### 📈 **Final Deliverable**

An interactive Power BI dashboard that provides:

* A real-time view of sales performance.
* Drill-down analysis by product, region, and time.
* Actionable insights to support business strategy and decision-making.

---

Would you like me to tailor this README specifically to **your version of the dashboard** (for example, if you used different visuals, colors, or added KPIs like “Sales per Customer” or “Average Order Value”)?
I can adjust it to sound like a personalized project summary for your **portfolio or GitHub**.

