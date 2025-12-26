# Product_Recommendation_Engine
DA_project
# Product Recommendation Engine (Market Basket Analysis)

## Overview
This project builds a **Product Recommendation Engine** using Market Basket Analysis. It identifies products frequently bought together and provides cross-sell opportunities for an e-commerce store.

## Features
- Cleaned and analyzed real-world e-commerce data.
- Generated frequent itemsets using the Apriori algorithm.
- Extracted association rules to identify product recommendations.
- Visualized customer purchase behavior and recommendation strength.
- Optimized large datasets for memory efficiency.

## Dataset
- Source: UCI Online Retail Dataset
- Contains transactional data including InvoiceNo, CustomerID, Product Description, Quantity, and Country.
- Only UK transactions and frequently purchased products were used to optimize memory usage.

## Methodology
1. **Data Cleaning**: Removed nulls, cancelled transactions, negative quantities.
2. **Basket Creation**: Converted transactions into a boolean matrix.
3. **Apriori Algorithm**: Generated frequent itemsets (support >= 1%).
4. **Association Rules**: Extracted rules with high confidence and lift.
5. **Visualizations**: Top products, basket size, top recommendations, lift vs confidence.

## Results
- Top product pairs identified for cross-sell opportunities.
- Clear visualizations show customer purchase trends.
- Delivered a CSV file with recommended product pairs.

## Tools Used
- Python, Pandas, Matplotlib, mlxtend

## Future Work
- Implement **Collaborative Filtering** for personalized recommendations.
- Explore **time-based trends** in product purchases.
- Add **interactive dashboards** for real-time recommendations.

## Usage
1. Clone repo.
2. Place `Online Retail.xlsx` in `/data`.
3. Run Jupyter notebooks in `/notebooks` folder step by step.
4. Visualizations and recommendation CSV will be generated.
