# MSCS_634_Lab_6

## Purpose
This lab demonstrates association rule mining on a real transactional dataset using the **Apriori** and **FP-Growth** algorithms. The workflow covers data cleaning, transaction encoding, frequent itemset mining, association rule generation, and Seaborn-based visualizations for interpreting support, confidence, lift, and item co-occurrence patterns.

## Dataset
This notebook uses the **Online Retail** dataset from the UCI Machine Learning Repository. It contains transactional sales records for a UK-based online retailer and is a strong fit for market basket analysis because it includes invoice-level item purchases.

## What the notebook does
1. Loads and cleans the Online Retail dataset.
2. Removes cancellations, null descriptions, non-positive quantities, and non-positive prices.
3. Builds a basket matrix at the invoice-item level.
4. Visualizes:
   - most frequent individual items,
   - item co-occurrence heatmap,
   - top frequent itemsets from Apriori,
   - top frequent itemsets from FP-Growth,
   - confidence vs. lift for association rules.
5. Mines frequent itemsets using both algorithms with the same minimum support.
6. Generates rules using the same confidence threshold.
7. Compares runtime and output quality between Apriori and FP-Growth.

## Key insights to discuss in your submission
- The most frequent retail products tend to dominate both the item frequency plot and the strongest co-occurrence pairs.
- FP-Growth is usually faster than Apriori because it avoids exhaustive candidate generation and instead compresses transactions into an FP-tree structure.
- High-lift rules are often more informative than high-confidence rules alone because lift accounts for how common the consequent already is.

## Challenges / decisions made
- The full Online Retail dataset is large, so the notebook keeps the analysis efficient by focusing on the **top 100 most frequent items** before transaction encoding.
- Support and confidence thresholds are set to practical values so that the notebook produces meaningful but manageable rule sets.
- The notebook includes timing code so the comparison between Apriori and FP-Growth is based on measured runtime rather than guesswork.

## Files
- `MSCS_634_Lab_6.ipynb` — main lab notebook
- `requirements.txt` — Python packages needed to run the notebook

## Run instructions
```bash
pip install -r requirements.txt
jupyter notebook
```

Open the notebook and run all cells in order.

## Suggested GitHub submission text
This repository contains my Lab 6 work for association rule mining using Apriori and FP-Growth on the UCI Online Retail transactional dataset. The notebook includes data cleaning, frequent itemset mining, association rule generation, comparative analysis, and visualizations created with Seaborn.
