# Data science assignments

My coursework at [Türkiye Yapay Zeka Akademisi](https://github.com/turkiyeyapayzekaakademisi/Data-Science). Each notebook follows a question from raw data through cleaning, analysis and interpretation. I write the analysis in English and keep the original Turkish prompts available for reference.

## Assignment index

| # | Notebook | Topics | Run |
|---|---|---|---|
| 01 | [E-commerce orders](assignments/01-ecommerce-orders/analysis.ipynb) | Missing values, duplicate records, IQR, grouped statistics and visualization | [Open in Colab](https://colab.research.google.com/github/shbnm93/data-science-assignments/blob/main/assignments/01-ecommerce-orders/analysis.ipynb) |

## 01 · What does a typical order look like?

**Electronics leads on both average and median order total.** Office ranks third by average, yet has the lowest median of any category. Its average of 1,266.85 is roughly four times its median of 315. For Office, a few large orders make the average a poor guide to a typical purchase.

![Mean and median order totals for six categories. Electronics leads on both measures. Office has the lowest median despite the third-highest mean.](assignments/01-ecommerce-orders/order-totals.png)

I started with 1,428 rows, removed 28 duplicates and excluded two ratings above 5. I kept the 92 orders with unusually high unit prices because the same price threshold applies to very different product categories.

Across the remaining **1,398 orders**, existing and new customers both averaged **4.01 out of 5** when rounded to two decimals. The [full analysis](assignments/01-ecommerce-orders/analysis.ipynb) shows how I handled missing ratings and why I interpret the small difference cautiously.

## Run the analysis

**Google Colab** · Open the notebook from the index and choose **Runtime → Run all**. The notebook fetches the [academy’s original CSV](https://github.com/turkiyeyapayzekaakademisi/Data-Science/blob/83714afaf2c880fe52a507991f4fd28713eb6e78/e_ticaret_veri_seti.csv) from a fixed revision. For offline use, save the CSV alongside the notebook as `ecommerce_dataset.csv`.

**Local Python** · With Python 3.12 on macOS or Linux, run these commands from the repository root.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter execute assignments/01-ecommerce-orders/analysis.ipynb
```

To work interactively, open the notebook in a Jupyter-compatible editor and select the Python interpreter from `.venv`.

## Adding another assignment

1. Copy the [starter notebook](templates/assignment.ipynb) into a new numbered folder such as `assignments/02-topic/analysis.ipynb`.
2. Link the data source, describe the question and document any cleaning decisions.
3. Run all cells from a fresh kernel, check the saved outputs for private information and add a row to the index.
