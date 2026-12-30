# Amazon Sales Dataset Analysis (Exploratory Data Analysis)

## Problem Statement
Analyse 100,000 synthetic Amazon sales records (2020–2024, 20 columns) to understand what drives revenue, unit sales and order cancellations, and turn the findings into business actions.

## Approach
1. Data quality checks (missing values, duplicates, amount reconciliation, field consistency)
2. Feature engineering: gross order value, discount amount, net product revenue, shipping cost ratio and date features
3. Univariate, bivariate, multivariate and temporal analysis
4. Hypothesis testing (Spearman, Kruskal-Wallis, chi-square)
5. Business recommendations

## Summary of Findings
- **Revenue:** median order value is about 714 and mean about 918 (right-skewed). The top 10% of orders bring in about 27% of revenue.
- **Discounts:** about 40% of orders sell at full price and 15% at a discount of 20% or more. Discounts show no meaningful link with quantity per order.
- **Order status:** 74.6% Delivered, 15.2% Shipped, 4.1% Pending, 3.0% Returned, 3.0% Cancelled.
- **Geography:** the United States accounts for about 70% of orders and India about 15%.
- **Category and payment:** category revenue is closely balanced (Electronics leads slightly). Average order value is similar across payment methods.
- **Shipping:** cost changes little with order value, so it weighs more heavily on small orders.
- **Cancellations:** no significant effect of payment method, country, state, order size, seller or month.
- **Trends:** sales are flat across the five years, with no clear seasonality.

## Recommendations
- A/B test reducing discounts of 20% and above.
- Offer bundles or a free-shipping threshold for small orders.
- Follow up pending orders and study why orders are returned or cancelled.
- Judge sellers on cancellation rates only above a minimum order count.
- Fix the location and product master data.

## Data Limitations
- The data is synthetic, so findings should be validated on real sales.
- City and state often conflict with country, and one product ID maps to several categories.
- There is no cost-of-goods data, so profit margins cannot be measured.

## Repository Contents
| File | Description |
|---|---|
| `Amazon_Sales_EDA.ipynb` | Full analysis with code, charts and insights |
| `Amazon.csv` | Original dataset |
| `README.md` | Project overview |

## How to Run
```bash
pip install numpy pandas matplotlib seaborn scipy jupyter
jupyter notebook Amazon_Sales_EDA.ipynb
```
Keep `Amazon.csv` in the same folder as the notebook.

**Tools:** Python, pandas, NumPy, Matplotlib, Seaborn, SciPy
