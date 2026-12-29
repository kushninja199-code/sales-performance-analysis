# 📊 Superstore Sales Analysis

A menu-driven sales analysis dashboard built in a Jupyter Notebook. It uses the Sample Superstore dataset to answer business questions about sales, profit, regions, products and customers.

## ❓ Questions it answers

| Option | Question |
|:------:|----------|
| 1 | Which product category generates the highest profit? |
| 2 | Which month has the highest sales? |
| 3 | Which region performs best? |
| 4 | Which products generate the most profit? |
| 5 | How do discounts affect sales and profit? |
| 6 | What is the relationship between sales and profit? |
| 7 | Which customer segments generate the most profit? |
| 8 | How did monthly sales look in a chosen year? |
| 9 | Which year has the highest sales? |
| 0 | Exit |

## 🛠️ Built with

- **Python**
- **pandas** for data loading and analysis
- **Matplotlib** for charts
- **NumPy** for the trendline
- **Jupyter Notebook**

## 📁 Project structure

```
superstore-sales-analysis/
├── superstore_sales_analysis.ipynb
├── README.md
├── requirements.txt
└── data/
    └── Sample - Superstore.csv
```

## 🚀 Getting started

1. Clone the repository (replace `YOUR-USERNAME`):

   ```bash
   git clone https://github.com/YOUR-USERNAME/superstore-sales-analysis.git
   cd superstore-sales-analysis
   ```

2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Check that the dataset is at `data/Sample - Superstore.csv`.

4. Open the notebook:

   ```bash
   jupyter notebook superstore_sales_analysis.ipynb
   ```

5. Run all cells, then enter a number from the menu.

## 📈 Charts included

- Line chart of monthly sales for a chosen year
- Bar charts of sales by year and by region
- Bar chart of the 10 most profitable products
- Scatter plot of sales against profit, with a trendline
- Pie chart of profit by customer segment

## 🔮 Possible improvements

- Show month names instead of numbers
- Handle non-numeric input when choosing a year
- Turn the menu into an interactive web dashboard