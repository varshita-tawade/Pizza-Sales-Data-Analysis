# 🍕 Salsa & Slice: Pizza Sales Data Analysis

## 📌 Project Overview
This project focuses on analyzing a messy, real-world style sales dataset for a local pizza restaurant chain, **"Salsa & Slice"**. The objective was to clean the operational data, perform exploratory data analysis, and build a visualization dashboard to uncover hidden sales trends and actionable business insights.

## 🛠️ Tech Stack & Tools Used
* **Tool:** Microsoft Excel
* **Features Used:** Text to Columns, Data Cleaning (Typos & Missing Values), Advanced Formulas (`SUM`, `SUMIF`), Pivot Tables, and Pivot Charts.

## 🧹 Data Cleaning & Transformation Steps
1. **Text to Columns:** Handled raw comma-separated values (CSV) by parsing them into structured columns using `,` as a delimiter.
2. **Typo Correction:** Fixed critical data inconsistencies, such as changing misspelled entries like `"Peperoni"` to the standard `"Pepperoni"`.
3. **Handling Missing Values:** Discovered blank cells in the `Quantity_Sold` column (Rows 6 & 16) and imputed them with a baseline value of `1`.
4. **Feature Engineering:** Created a new calculated column `Total_Sales` using the formula:  
   `=Quantity_Sold * Price_Per_Pizza`

## 📊 Sales Dashboard Visual
![Pizza Sales Dashboard](dashboard.png)

## 💡 Key Insights & Business Discoveries
* **Top Revenue Generator:** **Pepperoni Pizza** outperformed all other menu items, reaching a peak of **48 sales** in a single day (04-05-2026).
* **Consistent Performer:** **Veggie Delight** shows highly steady, linear daily demand, making it a reliable revenue anchor.
* **Critical Operational Issue:** **Margherita Pizza** sales abruptly dropped to **0** on 06-05-2026. This indicates a potential inventory stock-out (running out of raw materials) or an unrecorded operational stoppage that needs the owner's immediate attention.

## 🚀 Business Recommendations
1. **Inventory Management:** Investigate the supply chain for Margherita ingredients to prevent sudden zero-revenue days.
2. **Targeted Marketing:** Run mid-week bundle promotions on the high-margin *Veggie Delight* to boost total weekly volumes.
