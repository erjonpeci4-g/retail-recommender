# Retail Recommender

What do people buy together? An analysis of about a million rows of sales from a UK online shop, in PySpark. Made for the Big Data module of my MSc in AI and Data Science.

Try it in your browser: [erjon.me/retail-recommender](https://erjon.me/retail-recommender)

## What is inside

1. Cleaning two years of orders
2. Sales by season, product and country
3. Customer groups with RFM and K-means
4. Products bought together with FP-Growth
5. Product suggestions per customer with ALS
6. One page of charts with the results

## Run it

```
pip install -r requirements.txt
jupyter notebook retail_recommender.ipynb
```

Spark needs Java. Download [Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) from UCI and save it next to the notebook as `online_retail_II.xlsx`.
