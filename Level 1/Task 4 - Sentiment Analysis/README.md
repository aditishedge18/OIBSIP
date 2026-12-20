# Task 4 – Sentiment Analysis

## Project Overview

This project uses machine learning and Natural Language Processing techniques to classify text messages into three sentiment categories: Negative, Neutral and Positive.

## Internship Details

- **Organization:** Oasis Infobyte
- **Domain:** Data Analytics
- **Task:** Sentiment Analysis

## Objective

To analyse text data and build a machine-learning model that identifies the sentiment expressed in a message.

## Dataset

- **Dataset:** English Twitter 3-Class Sentiment Dataset
- **Source:** [Hugging Face – Dataset](https://huggingface.co/datasets/meminksr/english-twitter-sentiment-59k)
- **Columns used:** `text` and `label`
- **Labels:** 0 = Negative, 1 = Neutral, 2 = Positive

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Loaded and inspected the dataset.
2. Checked missing values and duplicate records.
3. Cleaned text and prepared sentiment labels.
4. Visualised the sentiment distribution.
5. Split the dataset into training and testing sets.
6. Converted text into numerical features using TF-IDF.
7. Trained a Logistic Regression classification model.
8. Evaluated the model using accuracy, precision, recall, F1-score and a confusion matrix.
9. Tested the model using new sample sentences.
10. Exported predictions and evaluation results to CSV files.

## Model

- **Feature extraction:** TF-IDF Vectorizer
- **Classification algorithm:** Logistic Regression
- **Train-test split:** 80:20
- **Evaluation:** Accuracy, precision, recall, F1-score and confusion matrix

## Project Files

- `sentiment_analysis.ipynb` – Complete analysis and model implementation.
- `train.csv` – Original dataset file used.
- `sentiment_cleaned.csv` – Cleaned dataset.
- `sentiment_results.csv` – Actual and predicted sentiment results.
- `model_evaluation.csv` – Model evaluation metrics.

## Observation

The model successfully classified several sample sentences, but it also misclassified a neutral sentence as negative. This demonstrates that sentiment classification can be challenging when text contains limited contextual information.

## Conclusion

This project demonstrates how TF-IDF and Logistic Regression can be used to classify text sentiment. It also provides practical experience in text preprocessing, machine learning, model evaluation and prediction.

## Dataset Attribution

Dataset source: Hugging Face. Refer to the dataset page for its licence and attribution requirements.

## Author

Aaditi Shedge