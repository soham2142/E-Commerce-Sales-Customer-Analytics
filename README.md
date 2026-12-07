# E-Commerce Sales & Customer Analytics

**Question:** Where does revenue come from, and what is driving (or eroding) profit?

**Dataset:** 5,000 orders from Jan 2024 to Dec 2025 (13 columns). This is synthetic practice data generated for learning (see `data/DATASET_NOTES.txt`), so findings describe this dataset, not a real business.

**Tools:** Python (Pandas, NumPy, Matplotlib, Seaborn), SQL (SQLite), Excel, Power BI

## Key findings
- Revenue Rs 45.6M, profit Rs 11.0M, overall margin 24.2%, average order value Rs 9,112.
- **Discounts drive profit loss:** margin falls from 31.4% (no discount) to 9.3% (25% discount). All 150 loss-making orders had 20-25% discounts.
- Orders with 20-25% discounts are 21.1% of orders but only 10.2% of profit.
- Electronics generates 44.3% of revenue at a margin similar to other categories (about 24%).
- Revenue grew 5.4% in 2025 (Rs 22.2M to Rs 23.4M) with almost the same number of orders.
- 84.9% of customers ordered more than once; the top 10% of customers generate 28.0% of revenue.
- Sales channel, payment method and city show little variation in margin.

## Recommendations
1. Cap discounts at 15% and require approval above that.
2. A/B test whether lower discounts hold sales volume.
3. Protect Electronics availability and grow Sports and Home & Kitchen.
4. Focus on basket size and repeat purchases rather than deeper discounts.

## Caveats
Synthetic data, so patterns reflect how it was generated. Findings are associations, not causal effects.

## Files
- `E_Commerce_Sales_Analysis.ipynb`: full analysis (cleaning, trends, discounts, SQL, customers)
- `data/`: dataset and notes
- `charts/`: exported charts
