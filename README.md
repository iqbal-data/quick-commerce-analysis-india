# Quick Commerce Market Analysis (India)

> Exploratory analysis of 947,752 orders across 8 quick-commerce platforms, turning raw order data into answers on revenue, customer satisfaction, delivery speed, discounts and city expansion.

![Python](https://img.shields.io/badge/Python-3.9%2B-blue) ![pandas](https://img.shields.io/badge/pandas-data%20analysis-150458) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)

## Introduction

India's quick-commerce market is crowded, and platforms compete on delivery speed, price and service quality. This project analyses order-level data from **Blinkit, Zepto, Swiggy Instamart, Big Basket, Flipkart Minutes, Amazon Now, Dunzo and Jio Mart** to find out who is winning, why, and where the next growth opportunities are.

The notebook walks from data checking to business recommendations, so it works both as an analysis and as a template for similar projects.

## Dataset File

- **Raw File used:** `quick_commerce_data.csv` (Download From How to Download Section At End of Project)
- **Size:** 947,752 rows x 13 columns
- **Code File:** `quick_commerce_analysis.ipynb`

## Question To Solve

> **Which quick-commerce platforms and cities perform best, and what should a platform do to grow revenue and customer satisfaction?**

Seven specific questions are answered:

1. Which platform earns the most revenue, and which has the highest average order value?
2. How do customer ratings differ between platforms?
3. Does delivery time affect the delivery-partner rating?
4. What do Swiggy Instamart customers aged 30-39 in Mumbai buy most?
5. Which company-city pairs look best for expansion?
6. Do discounts raise order value, or only reduce revenue?
7. Which platform is the most operationally efficient?

## Skills Used or Tools Used

| Category | Details |
|---|---|
| Language | Python |
| Data handling | pandas, NumPy (`groupby`, `agg`, `pd.cut`, boolean filtering) |
| Visualisation | Matplotlib, Seaborn (bar, stem, box, line, KPI dashboard) |
| Preprocessing | scikit-learn `minmax_scale` |
| Environment | Jupyter Notebook |
| Skills shown | Data quality checks, segmentation, KPI design, custom scoring, business storytelling |

## Dataset Contains

| Column | Description |
|---|---|
| `Order_ID` | Unique order identifier |
| `Company` | Platform name (8 platforms) |
| `City` | City where the order was placed |
| `Customer_Age` | Age of the customer |
| `Order_Value` | Order amount in INR |
| `Delivery_Time_Min` | Delivery time in minutes |
| `Distance_Km` | Delivery distance in km |
| `Items_Count` | Number of items in the order |
| `Product_Category` | Category such as Dairy, Snacks, Household |
| `Payment_Method` | Payment type used |
| `Customer_Rating` | Customer rating, 1 to 5 |
| `Discount_Applied` | 1 = discount used, 0 = no discount |
| `Delivery_Partner_Rating` | Rating given to the delivery partner |

## KPI Headline

- **Total Orders:** 947,752
- **Total Revenue:** 541,082,997
- **Average Order Value (AOV):** 532
- **Average Customer Rating:** 3.0
- **Average Delivery Time:** 16 Minutes

## Analysis

1. **Data quality check:** confirmed data types, row count and zero missing values.
2. **Platform performance:** grouped revenue, AOV and ratings by company.
3. **Delivery analysis:** compared delivery time with partner rating, first by minute, then in five speed buckets (Very Fast to Very Slow) to reduce noise.
4. **Customer segmentation:** filtered Swiggy Instamart orders in Mumbai for ages 30-39 and ranked product categories.
5. **City expansion:** built a company-city summary and filtered for markets with rating >= 3.5, delivery <= 15 min and above-median order volume.
6. **Discount impact:** compared AOV and items sold with and without discounts.
7. **Efficiency score:** `Scaled Orders - Scaled Delivery Time` using min-max scaling.
8. **Dashboard:** summary KPI cards and a 2x2 company comparison chart.

## Every KPI Depth Explained and Insights

### 1. Total Revenue
```python
# Total order value per company, highest first
total_revenue_by_company = (
    df.groupby("Company")["Order_Value"]
      .sum()
      .sort_values(ascending=False)
)

plt.figure(figsize=(8, 5))
total_revenue_by_company.plot(kind="bar")
plt.title("Total Revenue by Company")
plt.xlabel("Company")
plt.ylabel("Total Revenue (INR)")
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```
<p align="left">
  <img src="https://github.com/user-attachments/assets/99b000fc-2c0b-4ba1-a55c-e5a9872cdacd" width="610">
</p>

- **Swiggy Instamart** leads at about 76M, followed by Blinkit and Zepto.
- **Jio Mart** is lowest at about 57M.

### 2. Average Order Value
```python
# Mean order value per company, highest first
avg_order_value_by_company = (
    df.groupby("Company")["Order_Value"]
      .mean()
      .sort_values(ascending=False)
)

plt.figure(figsize=(8, 5))
plt.stem(avg_order_value_by_company.index, avg_order_value_by_company.values)
plt.title("Average Order Value by Company")
plt.xlabel("Company")
plt.ylabel("Average Order Value (INR)")
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```
<p align="left">
  <img src="https://github.com/user-attachments/assets/bde17553-f863-4ba4-ac6a-082454b156ca" width="610">
</p>

- Order counts are nearly identical (about 118k per platform), so revenue differences come from **order value, not order volume**.
- Swiggy Instamart leads at about 645 per order; Jio Mart trails at about 480.

### 3. Customer Rating
```python
# Number of orders at each rating level (1-5) for every company
rating_counts = (
    df.groupby(["Company", "Customer_Rating"])
      .size()
      .unstack(fill_value=0)
)

rating_counts.plot(kind="bar", figsize=(10, 5))
plt.title("Customer Ratings by Company")
plt.xlabel("Company")
plt.ylabel("Number of Ratings")
plt.xticks(rotation=45)
plt.legend(title="Rating", bbox_to_anchor=(1, 1), loc="upper left")
plt.tight_layout()
plt.show()
```
<p align="left">
  <img src="https://github.com/user-attachments/assets/2ffe58a0-c853-4629-851c-abefc68044db" width="610">
</p>

- **Blinkit** rates best (about 3.6) with the most 4- and 5-star ratings.
- **Dunzo** rates worst (about 2.4); most of its ratings are 1 to 3 stars.
- The other platforms sit between about 2.8 and 3.3.

### 4. Delivery Time vs Partner Rating
```python
# Average partner rating for each delivery time (in minutes)
partner_rating_by_minutes = df.groupby("Delivery_Time_Min")["Delivery_Partner_Rating"].mean()

partner_rating_by_minutes.plot(kind="line", marker="o", figsize=(8, 5))
plt.title("Delivery Time vs Partner Rating")
plt.xlabel("Delivery Time (Minutes)")
plt.ylabel("Average Partner Rating")
plt.grid()
plt.tight_layout()
plt.show()
```
<p align="left">
  <img src="https://github.com/user-attachments/assets/821ec8e2-f055-4e49-92f0-7618ec3d8da4" width="610">
</p>

- Partner rating falls only about 0.02 points (about 3.80 to 3.78) from the fastest to slower buckets.
- **Delivery time has very little effect on partner rating** in this data.

### 5. Segment: Swiggy Instamart, Mumbai, Ages 30-39
```python
# Filter: Swiggy Instamart orders in Mumbai from customers aged 30 to 39
segment_df = df[
    (df["Company"] == "Swiggy Instamart")
    & (df["Customer_Age"] >= 30)
    & (df["Customer_Age"] < 40)
    & (df["City"] == "Mumbai")
]

segment_df["Product_Category"].value_counts(ascending=False)
```
- Top category is **Dairy** (368 orders), then Fruits & Vegetables (343) and Groceries (341).
- Everyday essentials lead for this group.

### 6. City Expansion
```python
# Performance summary for every company-city combination
city_performance = (
    df.groupby(["Company", "City"])
      .agg(
          Total_Orders=("Order_ID", "count"),
          Avg_Rating=("Customer_Rating", "mean"),
          Avg_Delivery=("Delivery_Time_Min", "mean"),
          Total_Revenue=("Order_Value", "sum"),
      )
      .round()          # rounded to whole numbers before the thresholds below are applied
      .reset_index()
)

# Keep only the markets that meet all three criteria
strong_markets = city_performance[
    (city_performance["Avg_Rating"] >= 3.5)
    & (city_performance["Avg_Delivery"] <= 15)
    & (city_performance["Total_Orders"] > city_performance["Total_Orders"].median())
]

strong_markets[["Company", "City"]]

plt.figure(figsize=(10, 5))
sns.barplot(data=strong_markets, x="City", y="Total_Revenue", hue="Company")
plt.title("Revenue in Top-Performing Markets")
plt.xlabel("City")
plt.ylabel("Total Revenue (INR)")
plt.xticks(rotation=45)
plt.grid(axis="y", alpha=0.3)
plt.tight_layout()
plt.show()
```
<p align="left">
  <img src="https://github.com/user-attachments/assets/b67d669e-9850-4f5f-bd91-1bf32b40c3bb" width="610">
</p>

- Seven markets pass all three filters: **Blinkit** in Amritsar, Bengaluru, Chennai, Gurgaon, Kolkata and Pune, and **Zepto** in Bengaluru.

### 7. Discount Impact
```python
# Do discounts increase order value and basket size, or just reduce revenue?
(`Discount_Applied`: 1 = discount used, 0 = no discount)

# How many orders used a discount?
df["Discount_Applied"].value_counts()

# Average order value with and without a discount
avg_order_value_by_discount = df.groupby("Discount_Applied")["Order_Value"].mean().round()
avg_order_value_by_discount

# Total items sold with and without a discount
items_by_discount = df.groupby("Discount_Applied")["Items_Count"].sum()
items_by_discount

# Plotting
fig, ax = plt.subplots(1, 2, figsize=(12, 5))

# Left: average order value
avg_order_value_by_discount.plot(kind="bar", ax=ax[0], edgecolor="black")
ax[0].set_title("Average Order Value")
ax[0].set_xlabel("Discount Applied (0 = No, 1 = Yes)")
ax[0].set_ylabel("Average Order Value (INR)")
ax[0].tick_params(axis="x", rotation=0)

# Right: total items sold
items_by_discount.plot(kind="bar", ax=ax[1], edgecolor="black")
ax[1].set_title("Total Items Count")
ax[1].set_xlabel("Discount Applied (0 = No, 1 = Yes)")
ax[1].set_ylabel("Total Items")
ax[1].tick_params(axis="x", rotation=0)

plt.tight_layout()
plt.show()
```
<p align="left">
  <img src="https://github.com/user-attachments/assets/1304f7e0-afd2-4fb6-80ed-f6f64f143a45" width="610">
</p>

- About **40%** of orders (379,846) used a discount.
- Discounted orders average about **712 vs 476** (roughly +50%).
- Items per order are almost the same (about 10.3), so larger baskets do not explain the gap.
- *Caveat:* there is no pre-discount price or baseline period, so this shows association, not cause.

### 8. Operational Efficiency Score
```python
Which company handles volume while delivering fastest?
Method: scale order volume and average delivery time to 0-1 (min-max), then
`Efficiency Score = scaled orders - scaled delivery time`. Higher is better.

# Orders handled and average delivery time per company
company_efficiency = (
    df.groupby("Company")
      .agg(
          Total_Orders=("Order_ID", "count"),
          Avg_Delivery=("Delivery_Time_Min", "mean"),
      )
      .reset_index()
)

# Scale both metrics to 0-1 so they can be compared on the same footing
company_efficiency[["Total_Orders_Scaled", "Avg_Delivery_Scaled"]] = minmax_scale(
    company_efficiency[["Total_Orders", "Avg_Delivery"]]
)

# More orders is good, slower delivery is bad
company_efficiency["Efficiency_Score"] = (
    company_efficiency["Total_Orders_Scaled"] - company_efficiency["Avg_Delivery_Scaled"]
)

company_efficiency = company_efficiency.sort_values("Efficiency_Score", ascending=False)
company_efficiency

#Plotting
plt.figure(figsize=(6, 5))
plt.bar(company_efficiency["Company"], company_efficiency["Efficiency_Score"], edgecolor="black")
plt.title("Operational Efficiency Score by Company")
plt.xlabel("Company")
plt.ylabel("Efficiency Score")
plt.xticks(rotation=45)
plt.grid(axis="both", linestyle="--", alpha=0.4)
plt.tight_layout()
plt.show()
```
<p align="left">
  <img src="https://github.com/user-attachments/assets/18126d89-5919-4136-9f3d-f37400533179" width="610">
</p>

- **Zepto** ranks first (fastest average delivery, about 9.6 min), then Blinkit and Flipkart Minutes.
- **Jio Mart** ranks last (slowest, about 23 min).
- Because order counts differ by less than 1%, delivery time is the real driver of this score.

## Key Insights

- **Swiggy Instamart wins on revenue through higher basket value**, not more orders.
- **Blinkit wins on customer satisfaction** and is the strongest expansion candidate (6 of 7 strong markets).
- **Zepto wins on speed** (about 9.6 min average) but does not lead on revenue.
- **Dunzo has the weakest ratings** despite a mid-range delivery time, which points to problems beyond speed.
- **Jio Mart is last on both revenue and delivery speed.**
- **Discounts are used on 4 in 10 orders** and go with higher order values, but the effect on profit is unknown.
- **Delivery speed does not strongly change how partners are rated.**

## Challenges Faced

- **Almost equal order counts across platforms,** which makes volume-based comparisons (and min-max scaling) very sensitive to tiny differences.
- **Inconsistent city spelling** (for example "Bengluru") that can split or hide results if not cleaned.
- **Noisy minute-level delivery data,** solved by grouping delivery times into speed buckets.
- **Rounding before filtering** in the expansion analysis changed which markets passed the thresholds.
- **Causality limits for discounts,** because the data has no pre-discount price or time baseline.
- **Hard-coded local file path,** which makes the notebook fail on other machines.

## Recommendations to Improve

1. **Swiggy Instamart:** protect the high-AOV advantage with bundles and category promotions (for example Dairy, the top category for urban 30-39 shoppers).
2. **Blinkit:** expand in the six strong cities, and use its rating lead in marketing.
3. **Zepto:** turn the speed lead into revenue with premium or larger-basket offers; Bengaluru is a proven market.
4. **Dunzo:** investigate the causes of low ratings (product quality, support, packaging) rather than only improving speed.
5. **Jio Mart:** focus on delivery operations first, since it is the slowest platform at about 23 min.
6. **Discounts:** run A/B tests to measure the real margin cost before extending discounts.
7. **Data:** add profit margin, order date and customer ID to enable trend, retention and profitability analysis.

## Conclusion

The analysis shows that quick-commerce leadership is not one thing: **Swiggy Instamart leads on revenue, Blinkit on customer satisfaction and expansion readiness, and Zepto on delivery speed.** Because order volumes are nearly equal, the competitive edge comes from basket value, service quality and speed. Discounts coincide with higher order values but need controlled testing before scaling. These findings give platforms a clear starting point for pricing, operations and city-expansion decisions.

## How to Download and Use Project

1. **Download the dataset** From this Link [Click here to view the dataset](https://drive.google.com/drive/folders/1izPKp12KxTswU7dsQ-qa-J_woSNbFTye?usp=sharing).
2. **Update the path** in the notebook's first code cell:
   ```python
   DATA_PATH = "data/quick_commerce_data.csv"
   ```
3. **Launch the notebook**
   ```bash
   jupyter notebook Quick_Commerce_Analysis.ipynb
   ```
4. Run all cells (**Kernel > Restart & Run All**).

## 👋 About Me

Hi, I'm **Iqbal Danish**, an aspiring **Data Analyst** passionate about turning raw data into clear, decision-ready insights.

- 🎓 **Background:** Currently pursuing a Bachelor of Business Administration (BBA)
- 🛠️ **Skills:** Excel, Statistics, Power BI, Python, SQL, and Interactive Dashboard Creation
- 💼 **Interests:** Data Analytics, Business Intelligence, Data Storytelling, and Retail/E-commerce Operations
- 🎯 **Currently:** Looking for a **Data Analyst** role.

**Let's connect**

- 💼 LinkedIn: _[your-linkedin-url]_
- 🐙 GitHub: _[your-github-url]_
- 📧 Email: _[your-email]_

⭐ *If you found this project helpful, please consider giving the repository a star!*
