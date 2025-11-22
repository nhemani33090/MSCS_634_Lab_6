# MSCS 634 – Lab 6: Association Rule Mining with Apriori and FP-Growth

This repository contains the completed work for **Lab 6 – Association Rule Mining with Apriori and FP-Growth** using the **Online Retail** dataset from the UCI Machine Learning Repository.

## Purpose of This Lab

- To understand how **Apriori** and **FP-Growth** can be used to mine frequent patterns in transactional data. 
- To apply **association rule mining** to discover meaningful relationships between products.
- To compare the **efficiency** and **output** of different frequent itemset algorithms.
- To practice using **visualizations** to interpret and communicate data mining results.

This lab includes data preparation, frequent itemset mining using both algorithms, association rule generation, visualization, and comparative analysis.


## How to Run This Lab

1. Clone or download this repository.
2. Place the dataset file `online_retail.xlsx` in the root of the repository.
3. Install the required Python packages:

```bash
pip install -r requirements.txt
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook MSCS_634_Lab_6.ipynb
```

5. Run all cells in order.

## Dataset

- **Name:** Online Retail  
- **Source:** UCI Machine Learning Repository  
- **Dataset File:** `online_retail.xlsx` (Excel)  
- **Description:** Item-level transaction data for a UK-based online retail store.

## Methods Used

- **Frequent Itemset Mining**
  - Apriori (min_support = 0.02)
  - FP-Growth (min_support = 0.02)
- **Association Rule Mining**
  - Generated rules from FP-Growth itemsets
  - Metrics: support, confidence, lift
- **Visualizations (Seaborn/Matplotlib)**
  - Top 10 frequent items barplot
  - Item co-occurrence heatmap (top 20 items)
  - Top frequent itemsets (Apriori and FP-Growth) barplots
  - Confidence vs. lift scatter plot for association rules

## Key Results

- **Frequent itemsets (Apriori):** 424  
- **Frequent itemsets (FP-Growth):** 424  
- **Association rules generated:** 208  


### Example Strong Rules (Support, Confidence, Lift)

1. `{PINK REGENCY TEACUP AND SAUCER, ROSES REGENCY TEACUP AND SAUCER} → {GREEN REGENCY TEACUP AND SAUCER}`  
   - Support: 0.026764  
   - Confidence: 0.901345  
   - Lift: 16.838565  

2. `{PINK REGENCY TEACUP AND SAUCER, GREEN REGENCY TEACUP AND SAUCER} → {ROSES REGENCY TEACUP AND SAUCER}`  
   - Support: 0.026764  
   - Confidence: 0.858974  
   - Lift: 15.002087  

3. `{JUMBO STORAGE BAG SUKI, JUMBO BAG PINK POLKADOT} → {JUMBO BAG RED RETROSPOT}`  
   - Support: 0.023835  
   - Confidence: 0.836449  
   - Lift: 7.496097  

These rules indicate strong co-purchase patterns among specific teacup sets and jumbo storage bags, which could be used for product bundling or recommendation strategies.

## Comparative Analysis: Apriori vs. FP-Growth

- Both algorithms produced the **same number of frequent itemsets (424)** at `min_support = 0.02`.  
- **FP-Growth** is more efficient and scalable:
  - Avoids explicit candidate generation
  - Uses a compressed FP-tree representation
  - Requires fewer passes over the data
- **Apriori** is easier to understand conceptually but becomes slower as the dataset grows.

## Challenges and Decisions

1. **Large dataset and memory usage**
   - The original dataset has over 500,000 rows and thousands of products.
   - **Solution:** Filtered to **United Kingdom** orders and sampled **8,000 invoices**.

2. **Too many unique items**
   - Many items appear only a few times, leading to a very wide basket matrix.
   - **Solution:** Restricted to items with **at least 100 occurrences** in the sample.

3. **Potential memory errors with Apriori**
   - Apriori is sensitive to the number of items and transactions.
   - **Solution:** Reduced dimensionality and used a relatively higher support threshold (0.02).

4. **Visual clutter**
   - Heatmaps and plots can be hard to interpret with too many items.
   - **Solution:** Limited visualizations to the **top 10–20 items**.
