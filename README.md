# Olist e-commerce analysis

Exploratory analysis of about 100,000 orders placed between September 2016 and October 2018 on Olist, a Brazilian e-commerce marketplace: revenue, product categories, geography, delivery times and payment methods.

## Key findings

- **Scale:** 96,478 delivered orders, R$ 13.2 M of revenue on delivered orders, R$ 137 average order value.
- **Categories:** health and beauty (`beleza_saude`) is the top category by revenue (R$ 1.23 M), ahead of watches and gifts and of bed, bath and table. The top 3 categories make up about 26 % of revenue, so revenue is spread over many categories.
- **Geography:** São Paulo state accounts for about 42 % of delivered orders and 38 % of revenue, followed by Rio de Janeiro and Minas Gerais. Orders from other states have a higher average value.
- **Delivery:** delivery takes 12 days on average (median 10); 92.6 % of orders arrive on or before the estimated date.
- **Payment:** credit cards are used for 74 % of transactions and 78 % of the value paid, with 3.5 instalments on average; the *boleto* (bank slip) comes second with 19 % of transactions.

## Figures

| | |
|---|---|
| ![Monthly revenue](monthly_revenue.png) | ![Top categories](top_categories.png) |
| ![Revenue by state](state_analysis.png) | ![Delivery times](delivery_distribution.png) |

![Payment methods](payment_methods.png)

## How to run

1. Download the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) from Kaggle and put the CSV files in `data/` (they are not stored in this repository because of their size).
2. Install the dependencies: `pip install pandas numpy matplotlib seaborn notebook`
3. Open `analysis.ipynb` and run all cells.

## Tools

Python, pandas, NumPy, Matplotlib, seaborn, Jupyter.
