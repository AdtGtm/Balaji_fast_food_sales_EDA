# Balaji Fast Food Sales - EDA

## Project Overview
This project is an exploratory data analysis (EDA) of sales data from Balaji Fast Food. I looked at the 7 food and drink items they sell to see which ones bring in the most and least money, and how to fix the pricing so every item earns a fair share.

## Business Problem
Balaji sells 7 items: Aalopuri, Vadapav, Panipuri, Frankie, Sandwich, Cold Coffee, and Sugarcane Juice. Right now, only a few items are in high demand, and prices are uneven.

The main problem is **fair pricing and balanced sales**:
- Some low-priced items get steady orders, yet still make less money overall.
- Some items get fewer orders, so their sales stay low.
- The goal is to balance selling prices so every item can earn fair money and sales.

How I plan to fix it:
- Check which items make the most and least money, and see why.
- Raise prices on low-priced items that are in demand but still earn less total money.
- Give discounts on low-demand items at good times (time of day and week/month) to pull in more buyers.

## Dataset
- **Source:** Kaggle (Balaji Fast Food Sales dataset).
- **Note:** The CSV dataset is not stored in this repository. Please check the Kaggle dataset link to get the raw data.
- **Columns:** `order_id`, `date`, `item_name`, `item_type`, `item_price`, `quantity`, `transaction_amount`, `transaction_type`, `received_by`, `time_of_sale` (1,000 rows in total).

## Tools & Technologies
- **Language:** Python
- **Environment:** Google Colab
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn

## Methodology
1. **Data Cleaning:** Checked for missing values and replaced the 107 blank values in `transaction_type` with `"Unknown"`. Cleaned up `item_name` by removing extra spaces and converting text to lowercase.
2. **Column Changes:** Renamed `received_by` to `Gender` and changed `"Mr."` / `"Mrs."` to `"Male"` / `"Female"`.
3. **Date Formatting:** Fixed mixed date formats using `pd.to_datetime(..., format="mixed")` and created separate columns for `Year`, `Month`, `Day of the Date`, and `week` (first, second, third, and last week).
4. **Exploratory Data Analysis (EDA):** Checked orders, quantities sold, and total money made by item, gender, month, time of day, week of the month, and payment type.
5. **Data Visualization:** Used bar charts, pie charts, and line plots to show the patterns and compare the items via _matplotlib_ and _seaborn_.

## Key Insights
- **Orders & Quantity:** Cold Coffee (161 orders, 1,361 sold) and Panipuri (150 orders, 1,226 sold) are the most popular. Sandwiches have the fewest orders (129), and Vadapav has the lowest total quantity sold (1,006).
- **Revenue:** Higher-priced items make the most money—Sandwich (65,820), Frankie (57,500), and Cold Coffee (54,440). Lower-priced items like Vadapav (20,120) and Aalopuri (20,880) make the least.
- **Gender:** Men placed more orders (512) and spent more (143,440) than women (488 orders, 131,790 spent). Men ordered more Aalopuri and Sandwiches, while women ordered more Frankie.
- **Time Period:** The data covers 12 months in total—April 2022 to March 2023 (9 months in 2022 and 3 months in 2023).
- **Months:** May had the most orders (mostly because of Aalopuri), October was second, and April had the fewest.
- **Time of Day:** Nighttime brings in the highest quantity and the most revenue, especially for Frankie, Sandwich, and Cold Coffee.
- **Weeks:** The last week of the month has the most orders and highest revenue, followed by the first week.
- **Payments:** Customers pay with Cash more often than Online.

Note: Business recommendations are mentioned in the documentation. See the full report in [EDA on Balaji Fast Food Sales.docx](EDA%20on%20Balaji%20Fast%20Food%20Sales.docx).

## Repository Structure
```
balaji-fast-food-sales-eda/
│
├── README.md                          # Project documentation
├── Balaji_Fast_Food_Sales_EDA.ipynb   # Python analysis and code notebook
└── EDA on Balaji Fast Food Sales.pdf  # Complete case study report
```
