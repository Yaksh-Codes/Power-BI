 <div align="center">

# 🛍️ Sales & Product Analysis Dashboard

### An interactive Power BI dashboard for analyzing sales performance, product trends, brand contributions, inventory distribution, and order status.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-7C09DA?style=for-the-badge)
![Data Analytics](https://img.shields.io/badge/Data%20Analytics-2E86C1?style=for-the-badge)
![Data Visualization](https://img.shields.io/badge/Data%20Visualization-27AE60?style=for-the-badge)

**[🎥 Watch Video Walkthrough](#-video-walkthrough)** · **[📊 Explore Dashboard](#️-dashboard-preview)** · **[🛠️ Tools & Skills](#️-tools--skills)**

⭐ *If you find this project useful, please give it a star!*

</div>

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Dashboard Preview](#️-dashboard-preview)
- [Video Walkthrough](#-video-walkthrough)
- [Business Questions Answered](#-business-questions-answered)
- [Key Analytical Areas](#-key-analytical-areas)
- [Dataset](#-dataset)
- [Dashboard Features](#-dashboard-features)
- [Tools & Skills](#️-tools--skills)
- [Repository Structure](#️-repository-structure)
- [How to Run](#-how-to-run)
- [Business Recommendations](#-business-recommendations)
- [Author](#-author)

---

## 🎯 Project Overview

The **Sales & Product Analysis Dashboard** is an interactive Business Intelligence project developed using Microsoft Power BI.

The main objective of this project is to analyze business sales performance, understand product-level trends, evaluate brand contributions, monitor inventory distribution, and examine order status patterns through interactive data visualizations.

The report consists of two dashboard pages:

1. **Sales Overview:** Provides insights into total orders, total revenue, category-wise sales, brand-wise orders, and city-tier order distribution.
2. **Product Analysis:** Focuses on gender-wise orders, inventory size distribution, brand-wise revenue, city-tier revenue, product-level details, and order status.

The dashboard helps users explore business data, compare performance across different dimensions, and understand important business metrics through a visually interactive reporting environment.

## 🖼️ Dashboard Preview

### 1. Sales Overview

> 📸 Add your actual Sales Overview dashboard screenshot at `images/sales_overview.png`.

![Sales Overview Dashboard](images/sales_overview.png)

**Key components:**
- Total Orders
- Total Revenue
- Data As Of
- Category-wise Sales Analysis
- Brand-wise Order Analysis
- City-Tier Order Analysis

### 2. Product Analysis

> 📸 Add your actual Product Analysis dashboard screenshot at `images/product_analysis.png`.

![Product Analysis Dashboard](images/product_analysis.png)

**Key components:**
- Gender-wise Order Analysis
- Inventory Size Analysis
- Brand-wise Revenue Analysis
- City-Tier Revenue Analysis
- Product Details Table
- Order Status Analysis

## 🎥 Video Walkthrough

> 🎬 Add your Power BI project demonstration video link below.

**▶️ [Click here to watch the complete project walkthrough](https://drive.google.com/file/d/10cr0lrE5lAbbLCMpOU25m6sVAsWFdTdn/view?usp=drive_link)**

The video demonstrates both dashboard pages, their visualizations, interactive filters, and the overall functionality of the report.

## ❓ Business Questions Answered

This dashboard helps explore the following business questions:

1. What are the overall Total Orders and Total Revenue?
2. How do different product categories perform in terms of orders and selling price?
3. Which brands contribute more to the overall order volume?
4. How are orders distributed across different city tiers?
5. How are orders distributed across gender categories?
6. How is inventory distributed across different product sizes?
7. Which brands contribute more revenue?
8. How does revenue vary across different city tiers?
9. What are the sales and revenue details of individual products?
10. How are orders distributed across different order statuses?

## 💡 Key Analytical Areas

The project focuses on the following analytical areas:

| Analytical Area | Business Purpose |
|---|---|
| Sales Performance | Monitor total orders and revenue |
| Category Analysis | Compare product category performance |
| Brand Analysis | Evaluate brand-wise orders and revenue |
| City-Tier Analysis | Understand geographical order and revenue distribution |
| Gender Analysis | Examine gender-wise order patterns |
| Inventory Analysis | Monitor inventory units across product sizes |
| Product Analysis | Examine individual product performance |
| Order Status Analysis | Understand order status distribution |

**Note:** Specific numerical findings and business rankings should be added after validating the actual dashboard values.

## 📂 Dataset

The Power BI report contains business data related to sales, products, brands, inventory, and orders.

The report analyzes the following information:

- Product Name
- Brand Name
- Product Category
- Total Orders
- Total Revenue
- Selling Price
- Gender
- City Tier
- Inventory Units
- Product Size
- Order Status

**Dataset file:** Add the original source dataset in the `data/` folder if it is available and permitted for sharing.

> Note: The original dataset source, row count, column count, and reporting period have not been independently established here. They should be documented after checking the source data.

## ✨ Dashboard Features

### Sales Overview

- **KPI Cards:** Total Orders and Total Revenue.
- **Data Reference:** Data As Of indicator.
- **Category Analysis:** Compares Total Orders and Selling Price across product categories.
- **Brand Analysis:** Visualizes brand-wise order performance.
- **City-Tier Analysis:** Displays order distribution across city tiers.
- **Interactive Slicers:** Product Category, Brand Name, and City Tier.

### Product Analysis

- **Gender Distribution:** Donut chart for gender-wise orders.
- **Inventory Distribution:** Column chart showing inventory units by size.
- **Brand Revenue:** Compares revenue across different brands.
- **City-Tier Revenue:** Analyzes revenue across city tiers.
- **Product Details:** Detailed product-level information in tabular format.
- **Order Status:** Donut chart representing order status distribution.

## 🛠️ Tools & Skills

| Tool / Technology | Purpose |
|---|---|
| **Microsoft Power BI Desktop** | Dashboard development and interactive reporting |
| **Power Query** | Data preparation and transformation |
| **DAX** | Measures and analytical calculations |
| **Data Modeling** | Organizing data for analysis |
| **Power BI Visualizations** | Presenting business insights |
| **CSV / Source Data** | Business data input, if applicable |

**Skills Demonstrated:** Business Intelligence · Data Analytics · Data Visualization · KPI Analysis · Interactive Dashboard Development · Product Analysis · Sales Analysis · Business Reporting

## 🗂️ Repository Structure

```text
PowerBI-Sales-Product-Analysis/
│
├── dashboard/
│   └── Practical_Report_2.pbix
│
├── data/
│   └── Source_Dataset.csv
│
├── images/
│   ├── sales_overview.png
│   └── product_analysis.png
│
├── LICENSE
├── .gitignore
└── README.md
```

> Include the source dataset only if you have access and permission to publish it. Remove placeholder files from the structure if they are not available.

## 🚀 How to Run

Follow these steps to explore the Power BI dashboard:

**1. Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/PowerBI-Sales-Product-Analysis.git
```

**2. Open the project folder**

Navigate to the downloaded repository.

**3. Install Power BI Desktop**

Download and install Microsoft Power BI Desktop:

https://powerbi.microsoft.com/desktop/

**4. Open the Power BI report**

Navigate to the `dashboard/` folder and open:

`Practical_Report_2.pbix`

**5. Configure the data source**

If Power BI requests the original source data, navigate to:

Home → Transform Data → Data Source Settings

Update the source path according to your local dataset location.

**6. Refresh and explore**

Click Refresh if the source data is available, then explore both dashboard pages and their interactive features.

## ✅ Business Recommendations

Based on the analytical capabilities of this dashboard, businesses can investigate the following opportunities:

1. **Sales Performance Monitoring:** Regularly monitor Total Orders and Total Revenue to understand overall business performance.
2. **Category Optimization:** Compare category-level performance to identify products that may require additional attention.
3. **Brand Performance Evaluation:** Use brand-wise order and revenue analysis to support brand-level planning.
4. **Regional Strategy:** Examine city-tier order and revenue distribution to identify potential market opportunities.
5. **Customer Understanding:** Explore gender-wise order patterns to understand customer segments.
6. **Inventory Management:** Monitor inventory distribution across sizes to support stock planning.
7. **Order Monitoring:** Review order status distribution to identify areas requiring operational attention.

*These are analytical recommendations, not verified findings about specific underperforming categories, brands, or regions.*

## 👤 Author

**Yaksh Patel**

Aspiring Data Analyst | Data Science Enthusiast | Power BI Developer

🔗 **GitHub:** [Yaksh-Codes](https://github.com/Yaksh-Codes)

🔗 **LinkedIn:** [Yaksh Patel](https://www.linkedin.com/in/Yaksh19)

📧 **Email:** patelyaksh190@gmail.com

---

<div align="center">

### ⭐ Found this project helpful? Give it a star and share it! ⭐

**Thank you for visiting my project!**

</div>
