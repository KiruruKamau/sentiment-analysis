# 🎬 Advanced Sentiment Analysis & Topic Modeling on IMDB Reviews

## 📌 Project Overview
This project presents an end-to-end **Natural Language Processing (NLP)** pipeline applied to the **IMDB 50K Movie Reviews dataset**. The objective is to move beyond simple sentiment classification and provide **interpretable insights** by identifying the **latent topics that drive positive and negative sentiment** in user reviews.

The notebook integrates **exploratory analysis, text preprocessing, topic modeling, supervised learning, and visualization** to demonstrate a real-world NLP workflow suitable for both academic and industry applications.

---

## 🎯 Objectives
- Build a reliable **sentiment classifier** to predict positive and negative movie reviews  
- Perform **topic modeling** to uncover latent semantic themes  
- Analyze how extracted topics correlate with sentiment  
- Provide clear visual and textual interpretations of model outputs  

---

## 🧠 Methodology

### 1️⃣ Data Preprocessing
- Text normalization (lowercasing, punctuation removal)
- HTML and URL removal
- Tokenization
- Stopword removal
- Lemmatization

### 2️⃣ Exploratory Data Analysis (EDA)
- Review length distribution analysis
- Word frequency exploration
- Positive vs negative word clouds

### 3️⃣ Topic Modeling
- **Latent Dirichlet Allocation (LDA)** using Bag-of-Words
- **Non-negative Matrix Factorization (NMF)** using TF-IDF
- Topic interpretation via top keywords
- Interactive topic visualization using **pyLDAvis**

### 4️⃣ Sentiment Classification
- TF-IDF feature extraction
- Logistic Regression classifier
- Train/test split with stratification
- Model evaluation using:
  - Accuracy
  - Precision, Recall, F1-Score
  - Confusion Matrix

### 5️⃣ Topic–Sentiment Linking
- Topic probability distribution per review
- Aggregation of topic weights by sentiment
- Heatmap visualization showing which topics drive positive or negative sentiment

---

## 📊 Results
- **Sentiment Classification Accuracy:** ~89%
- Balanced precision and recall across both classes
- Interpretable topic structures revealing thematic drivers of sentiment
- Clear relationship between latent topics and emotional polarity of reviews

---

## 📁 Dataset
- **IMDB Movie Reviews Dataset (50,000 reviews)**
- Binary sentiment labels: *positive* and *negative*
- Publicly available via Kaggle

---

## 🛠️ Technologies Used
- Python  
- Pandas, NumPy  
- NLTK  
- Scikit-learn  
- Matplotlib, Seaborn  
- WordCloud  
- pyLDAvis  

---

## 📘 Notebook
The full analysis is contained in a single Jupyter Notebook:

👉 **[View Notebook on Google Colab](https://colab.research.google.com/drive/1gsmIo54ZVRJixxVqyb6VIN6riTgAn3_z?usp=sharing)**

---

## 🔍 Key Takeaways
- Classical NLP methods remain highly effective for large-scale text classification
- Topic modeling adds interpretability and insight beyond accuracy metrics
- Combining supervised and unsupervised learning strengthens analytical depth
- Clear narrative and visualization are essential for actionable NLP insights

---

## 🚀 Future Improvements
- Hyperparameter tuning for topic coherence
- Model comparison (Naive Bayes, SVM, LSTM, BERT)
- Topic coherence and stability metrics
- Error analysis on misclassified reviews
- Deployment as an interactive dashboard (Streamlit)

---

## 👤 Author
**[Timothy Kamau]**  
Data Analytics & Machine Learning  
Portfolio Project
