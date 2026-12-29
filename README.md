# retail_margin_pivot_analysis
Retail Sales Merging & Category Profit Analysis


Business Problem

Raw order logs contained only product SKUs and discount percentages, while unit prices and supplier costs were stored separately in a product catalog. The goal was to merge both datasets, calculate net revenue and net profit after discounts, and identify the most profitable product categories for completed orders.

Methodology & Formulas Used

• Relational Data Merging (XLOOKUP): Dynamically mapped Product_Name, Category, Unit_Price_AED, and Unit_Cost_AED from the Product_Catalog tab into Orders_Raw using locked cell ranges ($A$2:$A$5).
• Financial Modeling: Calculated post-discount Net_Revenue (=(Qty * Unit_Price) * (1 - Discount_Pct)) and Net_Profit (=Net_Revenue - (Qty * Unit_Cost)).
• Executive Aggregation (Pivot Table): Filtered out Returned and Cancelled orders to isolate Completed transactions across categories.

Key Business Findings

• Total Completed Revenue: 1,888 AED | Total Net Profit: 872 AED
• Highest Profit Volume: Electronics led total profit at 400 AED (1,120 AED revenue).
• Highest Profit Margin: Accessories achieved a 73.3% profit margin (264 AED profit on 360 AED revenue), making it the highest-margin category for promotional scaling.

Visual Output


Merged Orders Table


Category Profit Pivot Table


Tools Used

• Google Sheets / Microsoft Excel (XLOOKUP, Financial Formulas, Pivot Tables)

