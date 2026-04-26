# Email Priority Classification — NLP Project

Classifies emails into High, Medium, or Low priority using NLP.

## Dataset
100 emails with Spam/Ham labels converted to High/Medium/Low priority.

## Tech Stack
- Python, Jupyter Notebook
- NLTK — text preprocessing
- scikit-learn — TF-IDF + model training
- matplotlib, seaborn — charts

## Models Trained
| Model | Accuracy |
|-------|----------|
| Naive Bayes | 75% ✅ Best |
| Random Forest | 65% |
| SVM | 60% |

## How it works
1. Load emails from train.csv
2. Assign priority labels (High/Medium/Low)
3. Clean text — remove stopwords, lemmatize
4. TF-IDF vectorization (5000 features)
5. Train 3 models and compare
6. Predict priority of any new email

## Files
- `email_classification_complete.ipynb` — full project notebook
- `train.csv` — dataset
- `01_label_distribution.png` — label chart
- `02_confusion_matrix.png` — confusion matrix
- `03_model_comparison.png` — model comparison
- `04_top_keywords.png` — top keywords per class
