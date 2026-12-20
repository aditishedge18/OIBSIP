# House Prices Prediction

## Project Overview
This project uses machine learning to predict house prices based on property characteristics such as living area, overall quality, location, garage facilities and other features.

## Internship Details
- **Organization:** Oasis Infobyte
- **Domain:** Data Analytics
- **Level:** Level 2
- **Task:** House Prices Prediction

## Objective
To analyse housing data, prepare it for machine learning and build a regression model that predicts house sale prices.

## Dataset
- **Dataset:** Ames Housing Dataset
- **Target column:** `SalePrice`
- **Records:** 2,197 rows
- **Features:** 82 columns, including the SalePricetarget
- **Source:** [Dataset on GitHub](https://github.com/ignacioberdinas/ames-housing-dataset)

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Loaded and explored the housing dataset.
2. Checked data types, missing values and duplicate records.
3. Handled missing values while preserving meaningful missing categories.
4. Performed exploratory data analysis.
5. Visualised house-price distributions and feature relationships.
6. Separated input features and the target variable.
7. Split the data into training and testing sets.
8. Applied numerical imputation and categorical encoding through a preprocessing pipeline.
9. Trained a Random Forest Regression model.
10. Evaluated the model using MAE, RMSE and R².
11. Compared the model against a baseline predictor.
12. Exported prediction and evaluation results.

## Machine Learning Model
- **Algorithm:** Random Forest Regressor
- **Feature encoding:** One-Hot Encoding
- **Numerical missing values:** Median imputation
- **Categorical missing values:** Most-frequent imputation
- **Train-test split:** 80:20
- **Random state:** 42

## Final Model Results

| Evaluation Metric | Random Forest |
|---|---:|
| MAE | 15,426.17 |
| RMSE | 27,821.35 |
| R² Score | 0.8538 |

The model achieved an R² score of 0.8538 on the test dataset. Its MAE was 15,426.17 and its RMSE was 27,821.35.

## Project Files
- `house_price_prediction.ipynb` – Complete analysis and model implementation.
- `train.csv` – Original dataset.
- `house_prices_cleaned.csv` – Cleaned dataset from the exploratory cleaning stage.
- `house_price_predictions.csv` – Actual and predicted house prices from the corrected model.
- `model_evaluation.csv` – Final model evaluation metrics.
- `screenshots/` – Project visualisations.

## Conclusion
This project demonstrates how regression techniques can be used to predict house prices from property characteristics. The Random Forest model achieved an R² score of 0.8538 on the test set, showing that it captured a substantial portion of the variation in house prices.

## Author
Aaditi Shedge