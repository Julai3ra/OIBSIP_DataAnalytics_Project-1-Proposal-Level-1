# Exploratory Data Analysis (EDA) on Retail Sales Data

## Objective
The objective of this project is to explore and analyze customer shopping behavior using the Customer Shopping Dataset from Kaggle. Through this analysis, we aim to uncover insights related to product preferences, customer demographics, spending patterns, and store-wise performance.

## Dataset Overview

- **Columns:** `invoice_no`, `customer_id`, `gender`, `age`, `category`, `quantity`, `price`, `payment_method`, `invoice_date`, `shopping_mall`
- **Source:** Kaggle
- **Link:** https://www.kaggle.com/datasets/mehmettahiraslan/customer-shopping-dataset

## Steps Followed
1. Loaded the dataset using pandas
   - Imported the CSV file and performed initial data inspection.

2. Explored data structure & Checked for missing values
   - Checked for missing values, duplicates, and data types.

3. Descriptive statistics 
   - Calculate basic statistics.

4. Time-based & Category-wise Analysis
   - Analyzed sales trends over time and across categories.

5. Visualization
   - Present insights through bar charts, line plots, and heatmaps.

## Key Insights

1. **Monthly Sales Trends**
   - Sales vary by month, indicating seasonal or time-based impacts.
   - High revenue months can be targeted for special offers.

2. **Top Spending Customers**
   - A few customers (Top 10) contribute significantly to revenue.
   - Loyalty programs can be tailored for these customers.

3. **Popular Product Categories**
   - Certain categories are purchased more frequently.
   - Inventory planning can focus on these categories.

4. **Gender-wise Spending**
   - Spending behavior differs by gender.
   - Useful for targeted ads and campaigns.

5. **Payment Preferences**
   - Some payment methods dominate.
   - Checkout flow can be improved for popular payment options.

## Business Recommendations

- Implement loyalty programs for top customers.
- Focus inventory and marketing on popular categories.
- Design gender-specific promotions.
- Launch offers during high-sales months.
- Ensure seamless experience for preferred payment methods.

## Technologies Used

- **Language:** Python
- **Libraries:** pandas, matplotlib, seaborn
- **Environment:** Google Colab

## Outcome

This analysis provides actionable insights for enhancing customer experience, optimizing inventory, and improving business decisions using real retail transaction data.