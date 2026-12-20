# Wine Quality Prediction

## Project Overview

This project uses machine learning to predict the quality score of red wine based on its physicochemical properties. A Random Forest Regression model is trained using chemical measurements such as alcohol, acidity, sulphates, density and other features.

## Internship Details

- **Organization:** Oasis Infobyte
- **Domain:** Data Analytics
- **Level:** Level 2
- **Task:** Wine Quality Prediction

## Objective

To analyse red wine data, understand the relationship between chemical properties and wine quality, and build a machine learning model to predict wine quality scores.

## Dataset

- **Dataset:** Red Wine Quality Dataset
- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/186/wine+quality)
- **Original records:** 1,599
- **Columns:** 12
- **Input features:** 11
- **Target column:** `quality`
- **Missing values:** None found in the original dataset.

The dataset contains physicochemical measurements and quality ratings for red wine samples.

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Loaded and inspected the red wine dataset.
2. Checked data types, missing values and duplicate records.
3. Removed duplicate records.
4. Performed exploratory data analysis.
5. Visualised wine quality distribution and chemical properties.
6. Examined correlations between chemical properties and quality.
7. Split the data into training and testing sets.
8. Trained a Random Forest Regression model.
9. Evaluated the model using MAE, RMSE and R².
10. Compared the model against a baseline predictor.
11. Saved prediction results and evaluation metrics.

## Key Observations

- Alcohol had the strongest positive correlation with quality (0.480).
- Volatile acidity had the strongest negative correlation with quality (-0.395).
- Most wine samples had quality scores of 5 or 6.
- Correlation indicates association, not causation.

## Machine Learning Model

- **Algorithm:** Random Forest Regressor
- **Input features:** 11 chemical measurements
- **Target:** Numerical wine quality score
- **Train-test split:** 80:20
- **Random state:** 42
- **Number of trees:** 200

## Model Evaluation

| Metric | Random Forest | Baseline |
|---|---:|---:|
| MAE | 0.467 | 0.705 |
| RMSE | 0.617 | 0.844 |
| R² Score | 0.462 | -0.006 |

The Random Forest model performed better than the baseline on all three evaluation metrics. Its R² score of 0.462 indicates that it explains approximately 46.2% of the variation in wine quality scores on the test set.

The model provides a useful prediction baseline, although its performance is not sufficient to claim highly accurate wine-quality prediction.

## Project Files

- `wine_quality_prediction.ipynb` – Complete analysis and model implementation.
- `winequality-red.csv` – Original red wine dataset.
- `wine_quality_cleaned.csv` – Dataset after duplicate removal.
- `wine_quality_predictions.csv` – Actual and predicted quality scores.
- `model_evaluation.csv` – Model evaluation metrics.
- `screenshots/` – Data visualisations and model prediction graph.

## Conclusion

This project demonstrates how machine learning can be applied to wine-quality prediction using chemical properties. The Random Forest model performed better than a simple baseline predictor. The project provided practical experience in data cleaning, exploratory data analysis, visualisation, regression modelling and model evaluation.

## Dataset Attribution

Dataset provided by the UCI Machine Learning Repository. Refer to the dataset page for licensing and attribution information.

## Author

Aaditi Shedge