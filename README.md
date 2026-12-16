# Diwali Sales Analysis

Exploratory data analysis of last year's Diwali sales, to find where to focus for higher sales next Diwali.

## Business Problem

The business wants to increase sales and revenue this Diwali using last year's sales data. No KPIs or business document were provided.

## Key Findings

| Area | Finding |
|---|---|
| Total sales | 106.37 million (currency as in the data file) |
| Total orders | 27,981 |
| Gender | Women contribute 70% of sales |
| Age | The 26-35 group contributes 40% |
| States | Uttar Pradesh, Maharashtra, Karnataka and Delhi contribute 55% |
| Occupation | IT, Healthcare and Aviation lead, with about 38% together |
| Category | Food contributes 32% of sales |

Clothing has the most orders, but Food earns about double its sales.

## Recommendations

These are ideas to test, not guaranteed results.

- Focus Diwali ads on the four leading states and track cost per state.
- Offer gift combos to women aged 26-45.
- Promote festive Food gift packs and keep best sellers in stock.
- Test a Clothing and Footwear combo price in a few states.
- Test special offers for IT, Healthcare and Aviation buyers.

## Workflow

1. Load and explore the data.
2. Remove the empty columns `Status` and `Unnamed`, and repeated rows.
3. Fill missing `Amount` values with the product category average.
4. Group ages into ranges.
5. Analyze sales and orders with charts.
6. Write conclusions and actions.

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## Files

| File | Description |
|---|---|
| `Diwali_Sales_Analysis.ipynb` | [Analysis notebook](https://github.com/pratikpk7685-sys/diwali-sales-analysis-python/blob/main/Diwali_Sales_Analysis_Python_Code.ipynb) |
| `Diwali_Sales_Slides.pdf` | [Summary slides](https://github.com/pratikpk7685-sys/diwali-sales-analysis-python/blob/main/Diwali_Sales_Slides.pdf) |

## How to Run

```bash
pip install numpy pandas matplotlib seaborn jupyter
jupyter notebook Diwali_Sales_Analysis.ipynb
```

Place `Diwali Sales Data.csv` in the same folder as the notebook.

## Limitations

- Only one Diwali season is available, so future sales cannot be reliably predicted.
- There are no dates, costs or discounts, so profit and offer impact are not measured.
- Some `User_ID` values appear with different customer details, so repeat buying is not analyzed.

## Acknowledgement

Thanks to Grow Data Skills, Shashank Mishra and Shailja Mishra for guidance through the Data Analytics Bootcamp.

## Connect

**Pratik Karande**

- [LinkedIn](https://linkedin.com/in/pratikkarande7685)
- [GitHub](https://github.com/pratikpk7685-sys)
