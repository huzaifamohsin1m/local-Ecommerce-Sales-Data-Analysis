# 📈 Optimizing Growth for a Home-Based local E-Commerce (H1 2026 Data Analysis)

## 📌 Project Overview
This project features a data-driven consultancy framework designed for a local, home-grown e-commerce store managed entirely by a solo female entrepreneur. Operating from home, the business owner faced challenges tracking true profitability, balancing production costs, and identifying which product categories yielded the highest returns. 

Using raw transactional tracking sheets, I cleaned the dataset, engineered key financial metrics, and built an interactive dashboard in Google Sheets to help her optimize inventory, identify seasonal sales spikes, and protect her profit margins.

## 📊 Core Business Insights & Operational Recommendations
Through data aggregation and analysis of the first half of the year, several critical business milestones were uncovered:
- **Total Revenue Generated:** £4,830.00
- **Take-Home Net Profit:** £2,180.00
- **Healthy Overall Profit Margin:** 45.1% 
- **The Margin Engine:** While Apparel drives order volume (e.g., one order alone moved 20 units), **Electronics** is her true profit engine, generating **£1,050.00** in net profit from far fewer transactions. 
- **Seasonality & Scaling:** **April** was the peak sales month (£1,100.00). Recommendation: Increase marketing spend and inventory prep in late March to capture this seasonal surge.

## 🛠️ Data Engineering & Toolkit
- **Data Cleansing:** Standardized inconsistent date formats, corrected mixed data types, and isolated numeric inputs from raw text.
- **Feature Engineering:** Built automated columns to separate `Unit Price` from `Unit Cost`, accurately scaling them by `Quantity` to calculate `Total Revenue`, `Total Cost`, and `Net Profit` per order line.
- **Dashboard Architecture:** Formatted a professional, grid-free user interface. Integrated master-connected **Slicers** for *Region* and *Product Category* so the owner can filter her business metrics dynamically without needing to write complex formulas.

## 📂 Repository Contents
- `E-Commerce Sales & Profitability Analysis for Q1/Q2.xlsx` (The fully polished, interactive spreadsheet)
- `Dashboard.png` (High-resolution screenshot of the final interactive dashboard)
- `README.md` (This project documentation)

## 🎛️ Dashboard Interface Preview
![Dashboard Preview](dashboard_preview.png)
