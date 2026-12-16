# Quick Commerce Market Analysis (India)

> Exploratory analysis of 947,752 orders across 8 quick-commerce platforms, turning raw order data into answers on revenue, customer satisfaction, delivery speed, discounts and city expansion.

![Python](https://img.shields.io/badge/Python-3.9%2B-blue) ![pandas](https://img.shields.io/badge/pandas-data%20analysis-150458) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)

## Introduction

India's quick-commerce market is crowded, and platforms compete on delivery speed, price and service quality. This project analyses order-level data from **Blinkit, Zepto, Swiggy Instamart, Big Basket, Flipkart Minutes, Amazon Now, Dunzo and Jio Mart** to find out who is winning, why, and where the next growth opportunities are.

The notebook walks from data checking to business recommendations, so it works both as an analysis and as a template for similar projects.

## Dataset File

- **File used:** `quick_commerce_data.csv`
- **Size:** 947,752 rows x 13 columns
- **Location:** `In Raw_csv` 
- **Data quality:** no missing values in any column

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

```
- **Blinkit** rates best (about 3.6) with the most 4- and 5-star ratings.
- **Dunzo** rates worst (about 2.4); most of its ratings are 1 to 3 stars.
- The other platforms sit between about 2.8 and 3.3.

### 4. Delivery Time vs Partner Rating
- Partner rating falls only about 0.02 points (about 3.80 to 3.78) from the fastest to slower buckets.
- **Delivery time has very little effect on partner rating** in this data.

### 5. Segment: Swiggy Instamart, Mumbai, Ages 30-39
- Top category is **Dairy** (368 orders), then Fruits & Vegetables (343) and Groceries (341).
- Everyday essentials lead for this group.

### 6. City Expansion
- Seven markets pass all three filters: **Blinkit** in Amritsar, Bengaluru, Chennai, Gurgaon, Kolkata and Pune, and **Zepto** in Bengaluru.

### 7. Discount Impact
- About **40%** of orders (379,846) used a discount.
- Discounted orders average about **712 vs 476** (roughly +50%).
- Items per order are almost the same (about 10.3), so larger baskets do not explain the gap.
- *Caveat:* there is no pre-discount price or baseline period, so this shows association, not cause.

### 8. Operational Efficiency Score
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

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/quick-commerce-analysis.git
   cd quick-commerce-analysis
   ```
2. **Create and activate a virtual environment** (optional but recommended)
   ```bash
   python -m venv venv
   source venv/bin/activate      # Windows: venv\Scripts\activate
   ```
3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
   `requirements.txt` should contain: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `jupyter`
4. **Add the dataset** to the `data/` folder as `quick_commerce_data_modified_cleaned.csv`.
5. **Update the path** in the notebook's first code cell:
   ```python
   DATA_PATH = "data/quick_commerce_data_modified_cleaned.csv"
   ```
6. **Launch the notebook**
   ```bash
   jupyter notebook Quick_Commerce_Analysis.ipynb
   ```
7. Run all cells (**Kernel > Restart & Run All**).

## About Me

Hi, I'm **[Your Name]**, an aspiring data analyst who enjoys turning raw data into clear business decisions. I work with Python, SQL and Excel, and I like building projects that answer real business questions.

- **LinkedIn:** [your-link]
- **GitHub:** [your-link]
- **Email:** [your-email]

If you found this project useful, please give it a star!
