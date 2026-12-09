# Retail-Sales-Dashboard-Power-BI
Interactive Power BI dashboard analyzing retail sales, revenue, profit, product performance, customer trends, and regional sales to generate valuable business insights and support data-driven decision-making.
I built a Retail Sales Analysis Dashboard in Power BI, starting from messy raw data. Here's the full journey. 📊

📂 The raw data
3 CSV files: 8,200 sales rows, 2,540 customers, 2,025 products.

🧹 What was wrong (and what I fixed in Power Query)
• 200 duplicate sales rows, 40 duplicate customers, 25 duplicate products
• Order dates in 4 different formats, plus 180 missing dates
• Payment mode written 18 different ways (UPI, Upi, upi, Phonepe...), plus 166 blanks and 61 "unknown"
• Product categories spelled in 19 ways, reduced to 6 clean categories
• Store names, genders and cities with mixed case, extra spaces and old names (Bangalore/Bengaluru, Bombay/Mumbai)
• Prices stored as text ("Rs.610"), 312 in the sales table alone
• Invalid values: negative or zero quantities, quantities of 500 and 999, discounts of -5% and 150%
• Missing values in quantity, price, discount, state, brand and cost price

🧱 The model
A star schema: one sales fact table connected to customer, product and date tables. Then I wrote DAX measures for Total Sales, Total Profit, Profit Margin %, Average Order Value, Discount % and Total Orders.

💡 What the clean data showed (about 7,600 valid orders)
• Total sales: about ₹30.6 crore, with a profit margin of about 26.6%
• Laptops (54%) and Mobiles (36%) bring in about 90% of all sales
• Accessories has the lowest margin (23%); Mobiles the highest (28.6%)
• Uttar Pradesh is the top state (22% of sales), then Maharashtra (16%)
• Delhi is the top store (22%), and the Online channel is close behind at 20%
• UPI is the most used payment mode
• Sales peaked in August 2025. 2025 (Jan to Nov) already beat the full year 2024

✅ Recommendation
Sales depend heavily on two categories. Growing Home Appliances and Accessories, and protecting Laptop and Mobile margins, would make revenue less risky.

🧠 What I learned
Data cleaning decides whether the numbers can be trusted. The dashboard is the easy part.

🔗 Project files: [GitHub link]

#PowerBI #DataAnalytics #PowerQuery #DAX #DataCleaning #RetailAnalytics #DataModeling #PortfolioProject
