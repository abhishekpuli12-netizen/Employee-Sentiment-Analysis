# Employee Sentiment Analysis

## Overview

This project analyzes employee email communications to evaluate employee sentiment, employee engagement, and potential flight risks using Natural Language Processing (NLP) and Machine Learning.

The project was implemented using Python, Hugging Face Transformers, Pandas, Scikit-learn, and data visualization libraries.

---

## Objectives

The project performs the following tasks:

- Sentiment Labeling (Positive, Neutral, Negative)
- Exploratory Data Analysis (EDA)
- Monthly Employee Sentiment Score Calculation
- Employee Ranking
- Flight Risk Identification
- Linear Regression for Sentiment Trend Prediction

---

## Dataset

The dataset contains employee email communications with the following attributes:

- Subject
- Body
- Date
- Sender

Additional features were engineered during preprocessing:

- Employee Name
- Month
- Year
- Message Length
- Word Count

---

## Methodology

### 1. Data Preprocessing

- Converted dates into datetime format
- Removed duplicate records
- Handled missing values
- Created employee identifiers
- Extracted month and year
- Calculated message length and word count

---

### 2. Sentiment Labeling

Employee email bodies were classified using the Hugging Face Transformer model:

cardiffnlp/twitter-roberta-base-sentiment-latest

Each email was labeled as:

- Positive
- Neutral
- Negative

---

### 3. Exploratory Data Analysis

The following analyses were performed:

- Dataset overview
- Missing values
- Sentiment distribution
- Monthly communication trend
- Employee communication frequency
- Message length distribution
- Word count distribution
- Word Cloud

---

### 4. Monthly Employee Score

Each email was assigned:

Positive = +1

Neutral = 0

Negative = -1

Monthly scores were calculated by grouping emails by employee and month.

---

### 5. Employee Ranking

Employees were ranked every month based on their monthly sentiment scores.

Generated:

- Top 3 Positive Employees
- Top 3 Negative Employees

---

### 6. Flight Risk Detection

Employees sending four or more negative emails within a rolling 30-day period were classified as Flight Risk employees.

---

### 7. Predictive Modeling

A Linear Regression model was trained using communication-based features including:

- Total Messages
- Average Message Length
- Average Word Count
- Total Words

Target Variable:

Monthly Sentiment Score

Evaluation Metrics:

- RMSE = 1.53
- MAE = 1.13
- R² = 0.06

The model serves as a baseline and demonstrates the relationship between communication behavior and employee sentiment.

---

## Results

The project successfully:

- Classified employee sentiment
- Generated detailed EDA
- Calculated monthly employee sentiment scores
- Ranked employees monthly
- Identified flight-risk employees
- Built and evaluated a predictive model

Flight Risk Employees:

- john.arnold

---

## Technologies

- Python
- Pandas
- NumPy
- Hugging Face Transformers
- Scikit-learn
- Matplotlib
- Seaborn
- WordCloud

---

## Project Structure

```
Employee-Sentiment-Analysis/

│
├── data/
├── visualizations/
├── report/
├── Employee_Sentiment_Analysis.ipynb
├── README.md
├── requirements.txt
```

---

## Future Improvements

- Fine-tune transformer models on organizational email datasets.
- Explore advanced regression models such as Random Forest or XGBoost.
- Incorporate additional communication features to improve predictive performance.
- Develop an interactive dashboard for HR analytics.

---

## Author

Puli Abhishek
