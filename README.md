# Fake News Detection Using Linguistic Features and Transformer-Based Models

## Project Overview

This project develops and evaluates machine learning, deep learning, and transformer-based approaches for automatic fake news detection.

The main objective is to classify news articles as Real or Fake using textual and linguistic information.

## Dataset

The project uses the WELFake Dataset.

- Real News (0)
- Fake News (1)
- Original dataset: 72,134 records
- Cleaned dataset: 63,676 records
- Training set: 44,573 records
- Validation set: 9,551 records
- Test set: 9,552 records

## Models

Six classification models were implemented:

1. TF-IDF + Logistic Regression
2. TF-IDF + Linear SVM
3. Linguistic Features + XGBoost
4. BiLSTM
5. DistilBERT
6. Hybrid Model (DistilBERT + Linguistic Features)

## Best Model Results

DistilBERT achieved the best performance on the test dataset.

| Metric | Score |
|---|---:|
| Accuracy | 99.39% |
| Precision | 99.58% |
| Recall | 99.08% |
| F1-score | 99.33% |
| ROC-AUC | 99.98% |

## Technologies

- Python
- Pandas and NumPy
- Scikit-learn
- TensorFlow
- PyTorch
- Hugging Face Transformers
- XGBoost
- Matplotlib

## Repository Structure

- `fake-news-detection-project.ipynb` — main project notebook
- `results/` — test results, predictions, and visualization graphs
- `Fake_News_Detection_Final_Report.pdf` — final project report
- `DATASET.md` — dataset description
- `METHODOLOGY.md` — methodology
- `RESULTS.md` — model evaluation
- `LIMITATIONS.md` — limitations and future improvements
- `RELATED_WORK.md` — related research
- `requirements.txt` — Python dependencies

## Author

Razak Rakhat
