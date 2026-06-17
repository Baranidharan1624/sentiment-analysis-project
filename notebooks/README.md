# Sentiment Analysis of Movie Reviews using Machine Learning

## Project Overview

This project performs Sentiment Analysis on IMDb movie reviews using Machine Learning techniques. The objective is to classify reviews as **Positive** or **Negative** based on their textual content.

The project demonstrates the complete machine learning workflow including data preprocessing, feature extraction, model training, evaluation, and comparison of multiple algorithms.

---

## Dataset

**Dataset:** IMDb Movie Reviews Dataset

* Total Reviews: 50,000
* Positive Reviews: 25,000
* Negative Reviews: 25,000

Columns:

* `review` – Movie review text
* `sentiment` – Positive or Negative sentiment label

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Jupyter Notebook

---

## Project Workflow

### 1. Data Preprocessing

* Removed duplicate records
* Converted text to lowercase
* Removed HTML tags
* Removed special characters
* Cleaned review text

### 2. Feature Engineering

Used **TF-IDF Vectorization** to convert text into numerical features.

### 3. Data Splitting

* Training Data: 80%
* Testing Data: 20%

### 4. Machine Learning Models

#### Logistic Regression

* Accuracy: 88.06%
* Precision: 87.21%
* Recall: 89.31%
* F1 Score: 88.25%
* ROC-AUC: 95.16%

#### Random Forest

* Accuracy: 83.95%
* Precision: 84.20%
* Recall: 83.73%
* F1 Score: 83.96%
* ROC-AUC: 91.63%

### 5. Cross Validation

5-Fold Cross Validation Accuracy:

* Average Accuracy: 88.32%

---

## Results

| Model               | Accuracy |
| ------------------- | -------- |
| Logistic Regression | 88.06%   |
| Random Forest       | 83.95%   |

**Best Performing Model:** Logistic Regression

---

## Conclusion

The Logistic Regression model achieved the highest performance for sentiment classification of movie reviews. The model successfully identifies positive and negative sentiments with an accuracy of 88.06% and ROC-AUC score of 95.16%.

This project demonstrates how Natural Language Processing (NLP) and Machine Learning can be applied to automatically analyze customer opinions and feedback.

---

## Applications

* Movie Review Analysis
* Product Review Classification
* Customer Feedback Analysis
* Social Media Sentiment Monitoring
* Brand Reputation Analysis

---

## Author

Baranidharan

Machine Learning Internship Project
