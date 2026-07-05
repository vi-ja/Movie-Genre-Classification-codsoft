# Movie-Genre-Classification-codsoft 
Project Overview: Movie Genre Classification using Machine Learning

Movie Genre Classification is a Machine Learning and Natural Language Processing (NLP) project that predicts the genre of a movie based on its plot summary. The model analyzes the textual description of a movie and classifies it into genres such as Action, Comedy, Drama, Horror, Romance, Thriller, Sci-Fi, and more.

In this project, the movie plot summaries are first preprocessed using NLP techniques such as text cleaning and tokenization. The cleaned text is then converted into numerical features using the TF-IDF (Term Frequency-Inverse Document Frequency) vectorization technique. These features are used to train multiple Machine Learning classification models, including Naive Bayes, Logistic Regression, and Support Vector Machine (SVM). The performance of each model is evaluated using metrics such as Accuracy, Precision, Recall, F1-Score, and Confusion Matrix, and the best-performing model is selected for prediction.

The trained model and TF-IDF vectorizer are saved using Joblib/Pickle, making them reusable for future predictions or deployment in a web application.

Objectives
Predict the genre of a movie from its plot summary.
Apply Natural Language Processing (NLP) techniques for text preprocessing.
Compare the performance of multiple Machine Learning algorithms.
Evaluate the models using standard classification metrics.
Build a reusable prediction model for future deployment.
Technologies Used
Python
Pandas
NumPy
Scikit-learn
NLTK
TF-IDF Vectorizer
Naive Bayes
Logistic Regression
Support Vector Machine (SVM)
Matplotlib
Seaborn
Joblib / Pickle
Project Workflow
Movie Dataset
      │
      ▼
Data Cleaning & Text Preprocessing
      │
      ▼
TF-IDF Feature Extraction
      │
      ▼
Train-Test Split
      │
      ▼
Model Training
(Naive Bayes, Logistic Regression, SVM)
      │
      ▼
Model Evaluation
      │
      ▼
Genre Prediction
      │
      ▼
Save Best Model (.pkl)
