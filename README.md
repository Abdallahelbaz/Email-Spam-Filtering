# 📧 Email Spam Filtering — NLP Classification

This project implements a machine learning–based email spam classifier using Natural Language Processing (NLP) techniques.  
The goal is to automatically classify emails as **spam** or **ham (not spam)** based on their textual content.

---

## 📊 Dataset

The dataset consists of labeled email messages:

- **spam** → unwanted or promotional emails  
- **ham** → legitimate emails  

Text data was preprocessed and transformed into numerical features suitable for machine learning models.

---

## ⚙️ Project Workflow

The notebook follows a standard NLP classification pipeline:

1. Data loading
2. Text preprocessing  
   - lowercasing  
   - punctuation removal  
   - tokenization  
3. Feature extraction (Bag-of-Words / TF-IDF)
4. Train–test split
5. Model training
6. Evaluation

---

## 🧠 Model

**Task:** Binary Text Classification  
**Approach:** NLP + Machine Learning  

The model learns patterns in email text to distinguish spam from legitimate messages.

---

## 🛠️ Technologies Used

- Python  
- Pandas  
- Scikit-learn  
- NLP vectorization (CountVectorizer / TF-IDF)  
- Jupyter Notebook  

---

## ▶️ How to Run

1. Open the notebook: