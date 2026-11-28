# Predicting Negative Reviews in Brazilian E-Commerce

**Work in progress**

## Overview

In this project, I analyze ~100k orders from Olist, a Brazilian e-commerce platform, to find out what drives negative customer reviews and whether they can be predicted before the customer leaves a review.

## Business Questions

1. What share of reviews is negative, and how does it change over time?
2. Does late delivery affect the review score?
3. Which product categories and regions get the worst reviews?
4. Can we predict a negative review using information available before the review?

## Data

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
— about 100k orders from 2016–2018. See [`data/README.md`](data/README.md) for details.

## Approach

1. **SQL (PostgreSQL)**: load the data, join tables, answer business questions
2. **Exploratory Data Analysis**: data cleaning and visualization in Python
3. **Statistical Testing**: check whether the differences are statistically significant
4. **Machine Learning**: build a model to predict negative reviews

## Key Findings

_Coming soon._

## Project Structure

```
├── data/          # data description (raw data is not committed)
├── sql/           # SQL scripts
├── notebooks/     # Jupyter notebooks with analysis
├── src/           # reusable Python code
└── reports/       # figures for the README
```

## How to Run

```bash
git clone https://github.com/<kkortty>/olist-negative-reviews.git
cd olist-negative-reviews
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Tech Stack

Python, pandas, NumPy, matplotlib, seaborn, SciPy, statsmodels, scikit-learn, PostgreSQL, Git