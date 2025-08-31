# -Sentiment-Bullying-Detection-in-Arabic-Text
 Sentiment &amp; Bullying Detection in Arabic Text
Got it ✅ I’ll draft a **README.md** for your project. Based on the uploaded code, this project performs **Arabic text preprocessing** and **bullying detection sentiment analysis** using multiple classifiers (Random Forest, Logistic Regression, SVM, Naive Bayes, ANN, etc.), with support for **ngram TFIDF** features and **SMOTE** balancing.

Here’s a suggested README:



# Sentiment & Bullying Detection in Arabic Text

This project provides a pipeline for **Arabic text preprocessing** and **machine learning classification** to detect **bullying behavior** in tweets. It supports multiple classifiers and evaluates them using different **ngram (unigram, bigram, trigram) TFIDF features** with **SMOTE** oversampling to handle class imbalance.

## 📌 Features

* Arabic text preprocessing (removes diacritics, punctuation, normalization, stopwords).
* Dataset loading from **Excel file (`data1.xlsx`)**.
* Encodes bullying categories and subtypes.
* Generates **visualizations** for data distribution.
* TFIDF feature extraction with **unigram, bigram, trigram** options.
* Handles imbalanced datasets with **SMOTE**.
* Trains and evaluates multiple classifiers:

  * Logistic Regression
  * Random Forest
  * Support Vector Machine (SVM)
  * Decision Tree
  * KNearest Neighbors (KNN)
  * Naive Bayes
  * Gradient Boosting
  * AdaBoost
  * Artificial Neural Networks (MLP)
* Evaluation using **KFold crossvalidation** (Precision, Recall, F1score, Accuracy).
* Generates **Confusion Matrices** and stores results in a CSV file.

## 🛠 Requirements

Install dependencies before running the script:

```bash
pip install U pip
pip install scikitlearn==1.2.2 imblearn keras tensorflow scikeras KerasPreprocessing
pip install pandas numpy matplotlib nltk
```

Download **Arabic stopwords** for NLTK:

```python
import nltk
nltk.download('stopwords')
```

## 📂 Dataset

The project expects an Excel file named **`data1.xlsx`** with at least the following columns:

* `tweet` – Arabic text data
* `Bullying` – Binary label (bullying or not)
* `type` – Type of bullying (if applicable)

## 🚀 Usage

Run the script:

```bash
python sentimental_analysis4_2_1_1__34_2345.py
```

Steps performed:

1. Loads and preprocesses dataset.
2. Vectorizes tweets with TFIDF.
3. Applies SMOTE to balance classes.
4. Trains multiple classifiers on unigram, bigram, and trigram features.
5. Saves evaluation metrics to `classification_results.csv`.

## 📊 Output

* **Pie charts** showing bullying distribution.
* **Histograms** of class distribution.
* **CSV file** (`classification_results.csv`) containing mean & median scores for each classifier and ngram setting.
* **Confusion matrices** printed in console.

## 📈 Example Evaluation Metrics

For each classifier and ngram setting, the script calculates:

* Precision (Mean & Median)
* Recall (Mean & Median)
* F1score (Mean & Median)
* Accuracy (Mean & Median)

## 🔮 Future Work

* Integrate deep learning (BERT, LSTM for Arabic NLP).
* Deploy as an API or web service.
* Expand dataset for more robust results.



