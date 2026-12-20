# Customer Segmentation Analysis

## Project Overview
This project uses customer transaction data to identify different customer groups based on their purchasing behaviour. K-Means clustering is used to segment customers and help businesses understand their customer base.

## Internship
- **Organization:** Oasis Infobyte
- **Track:** Data Analytics
- **Task:** Customer Segmentation Analysis

## Objective
To group customers using Recency, Frequency and Monetary (RFM) analysis and K-Means clustering.

## Dataset
- **Name:** UCI Online Retail Dataset
- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail)
- Contains retail transaction records from a UK-based online retailer.

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Imported and explored the dataset.
2. Handled missing values and duplicate records.
3. Removed cancelled transactions and invalid quantities or prices.
4. Calculated Recency, Frequency and Monetary values for each customer.
5. Applied log transformation and feature scaling.
6. Used the Elbow Method and Silhouette Score to evaluate cluster counts.
7. Applied K-Means clustering.
8. Analysed and visualised the resulting customer groups.

## Model Evaluation
The Silhouette Score was compared for cluster counts from 2 to 10. The highest observed score was **0.4256 for 2 clusters**, so a two-cluster model was selected for further analysis.

## Results
The project generates:
- `customer_segments.csv` – customer-level RFM values and assigned cluster.
- `cluster_summary.csv` – summary statistics for each customer cluster.

## Conclusion
This project demonstrates how RFM analysis and K-Means clustering can be used to explore customer purchasing behaviour and identify groups that may benefit from different marketing strategies.

*The final interpretation of each cluster should be based on its actual Recency, Frequency and Monetary values.*

## Author
Aaditi Shedge
