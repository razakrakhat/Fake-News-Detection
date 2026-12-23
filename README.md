# Fake News Detection Using Linguistic Features and Transformer-Based Models

## Project Overview
This project focuses on detecting fake news using machine learning, deep learning, and transformer-based models.

## Dataset
WELFake Dataset was used for binary classification:
- Real News (0)
- Fake News (1)

Final cleaned dataset: 63,676 records.

## Models
Six models were developed and evaluated:
1. Logistic Regression
2. Linear Support Vector Machine (SVM)
3. XGBoost
4. BiLSTM
5. DistilBERT
6. Hybrid Model

## Best Results

The DistilBERT model achieved the best test performance:

| Metric | Score |
|---|---:|
| Accuracy | 99.39% |
| Precision | 99.58% |
| Recall | 99.08% |
| F1-score | 99.33% |
| ROC-AUC | 99.98% |

## Technologies
- Python
- TensorFlow
- PyTorch
- Scikit-learn
- XGBoost
- Transformers
- Pandas
- NumPy
- Matplotlib

## Repository Contents
- `notebooks/` — project notebook
- `results/` — evaluation results
- `models/` — saved model files

## Author
Razak Rakhat
