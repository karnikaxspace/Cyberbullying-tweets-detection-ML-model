# Cyberbullying-tweets-detection-ML-model
cyberbullying Detection using Machine Learning is an NLP-based project that classifies social media tweets into multiple cyberbullying categories such as age, gender,  religion, ethnicity, other cyberbullying, and non-cyberbullying

📌 Project Overview

This project focuses on detecting and classifying cyberbullying in social media tweets using classical machine learning techniques. The goal is to identify different types of cyberbullying such as age-based, gender-based, religion-based, ethnicity-based bullying, and distinguish them from non-cyberbullying  content.

The project follows a complete machine learning pipeline including data cleaning, exploratory data analysis, feature extraction, model training, evaluation, and comparison.

📂 Dataset

Source: Kaggle – Cyberbullying Tweets Dataset

Data Type: Text (tweets)

Target Classes:

age

gender

religion

ethnicity

other_cyberbullying

not_cyberbullying

⚙️ Workflow
1️⃣ Data Preprocessing

Converted text to lowercase

Removed URLs, mentions, hashtags

Removed punctuation and numbers

Removed stopwords using NLTK

Removed duplicate rows

2️⃣ Exploratory Data Analysis (EDA)

Checked class distribution

Visualized category-wise tweet distribution

Generated word clouds for each cyberbullying category

3️⃣ Feature Extraction

Used TF-IDF Vectorization to convert text into numerical features

Limited noisy and irrelevant words automatically

4️⃣ Train-Test Split

80% training data

20% testing data

Stratified split to maintain class balance

🤖 Models Implemented
🔹 Logistic Regression (Final Model)

Achieved the most balanced performance

Simple, fast, and interpretable

Best suited for high-dimensional text data

🔹 Random Forest

Captured non-linear patterns

Slightly lower performance on ambiguous classes

🔹 Linear SVM

Performed competitively

Strong baseline for text classification

📊 Model Performance (Accuracy)
Model	Accuracy
Logistic Regression	~81%
Random Forest	~80%
Linear SVM	~81%

Logistic Regression was selected as the final model due to its balanced performance and interpretability.

📈 Evaluation Metrics

Accuracy

Precision

Recall

F1-score

Confusion Matrix

The model performs well on explicit cyberbullying categories, while ambiguous classes like not_cyberbullying remain challenging due to overlapping language patterns.

💾 Model Saving

The trained Logistic Regression model and TF-IDF vectorizer were saved using joblib for future inference and deployment.

🛠️ Technologies Used

Python

Pandas, NumPy

NLTK

Scikit-learn

Matplotlib, Seaborn

WordCloud

 🔗 Kaggle Dataset:
 
The dataset used in this project is publicly available on Kaggle:
https://www.kaggle.com/code/karnikakumari/cyberbullyingtweets
