# Methodology

## Proposed Approach

The proposed system detects fake news using six different machine learning and deep learning approaches. All models were evaluated using the same training, validation, and test datasets.

## Data Preprocessing

The following preprocessing steps were applied:
- Removal of unnecessary columns.
- Handling missing values.
- Combining news titles and text.
- Removing duplicate records.
- Stratified train-validation-test splitting.

## Implemented Models

### Logistic Regression
A traditional classification algorithm trained on TF-IDF text representations. It estimates the probability of a news article belonging to a class.

### Linear Support Vector Machine
A linear SVM classifier separates real and fake news using a maximum-margin decision boundary.

### XGBoost
A gradient boosting model trained using ten linguistic features, including word count, sentence count, uppercase ratio, punctuation counts, digit count, and unique word ratio.

### BiLSTM
A Bidirectional Long Short-Term Memory network processes text sequences in both directions to capture contextual dependencies.

### DistilBERT
A compact transformer model fine-tuned for binary text classification. It uses contextual representations to distinguish real and fake news.

### Hybrid Model
The hybrid architecture combines DistilBERT text embeddings with linguistic features. The combined feature vector has 778 dimensions: 768 transformer features and 10 linguistic features.

## Experimental Setup

- Dataset: WELFake
- Training samples: 44,573
- Validation samples: 9,551
- Test samples: 9,552
- Random state: 42
- Evaluation metrics: Accuracy, Precision, Recall, F1-score, and ROC-AUC.

## Evaluation Strategy

All six models were evaluated on the same test set. Their performance was compared using classification metrics, ROC curves, and confusion matrices.

## Model Selection

DistilBERT was selected as the best-performing model based on its test performance.

Its test accuracy was 99.39%, with an F1-score of 99.33%.
