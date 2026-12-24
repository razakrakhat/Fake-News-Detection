# Experimental Results

## Test Dataset

All six models were evaluated on the same test dataset containing 9,552 samples.

## Model Comparison

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| DistilBERT | 0.9939 | 0.9958 | 0.9908 | 0.9933 | 0.9998 |
| BiLSTM | 0.9645 | 0.9721 | 0.9490 | 0.9604 | 0.9953 |
| SVM | 0.9625 | 0.9587 | 0.9587 | 0.9587 | 0.9929 |
| Logistic Regression | 0.9560 | 0.9515 | 0.9515 | 0.9515 | 0.9908 |
| XGBoost | 0.8022 | 0.7599 | 0.8246 | 0.7909 | 0.8844 |
| Hybrid | 0.7886 | 0.8043 | 0.7057 | 0.7518 | 0.8513 |

## Best Model

DistilBERT achieved the best overall performance:

- Accuracy: 99.39%
- Precision: 99.58%
- Recall: 99.08%
- F1-score: 99.33%
- ROC-AUC: 99.98%

## Confusion Matrix

DistilBERT confusion matrix:

| | Predicted Real | Predicted Fake |
|---|---:|---:|
| Actual Real | 5201 | 18 |
| Actual Fake | 40 | 4293 |

The model correctly classified most test samples, with a small number of false predictions.

## Discussion

DistilBERT outperformed the other five models on the test dataset. BiLSTM and SVM also achieved strong results.

Traditional TF-IDF models provided competitive baselines, while XGBoost and the Hybrid model achieved lower performance in this experiment.

These results demonstrate that contextual transformer representations were highly effective for this dataset and experimental setup.

## Conclusion

DistilBERT was selected as the final model because it achieved the highest accuracy, F1-score, and ROC-AUC among the evaluated approaches.
