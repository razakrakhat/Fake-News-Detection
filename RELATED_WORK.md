# Related Work

## Introduction

Fake news detection has been widely studied using traditional machine learning, deep learning, and transformer-based architectures. Researchers have explored different approaches to identify misleading information through textual and linguistic patterns.

## Traditional Machine Learning

Traditional methods use numerical representations of text, such as Bag-of-Words and TF-IDF.

Common algorithms include:
- Logistic Regression
- Support Vector Machine (SVM)
- Naive Bayes
- Random Forest

These methods are computationally efficient and provide strong baseline results. However, they may have limitations in understanding complex contextual relationships.

## Linguistic Feature-Based Approaches

Verma et al. (2021) introduced the WELFake approach, combining linguistic features and word embeddings with voting-based machine learning classifiers.

Their experiments reported up to 96.73% accuracy on the WELFake dataset.

This research is particularly relevant because our project uses the same dataset.

## Deep Learning Approaches

Deep learning models can learn more complex textual patterns.

BiLSTM networks process text in both forward and backward directions, allowing them to capture contextual information from sequences.

CNN and recurrent neural networks have also been explored for fake news classification.

## Transformer-Based Approaches

BERT-based architectures use self-attention mechanisms to understand contextual relationships between words.

Transformer models can capture semantic information that traditional TF-IDF approaches may miss.

A recent study using a progressive BERT-based approach on WELFake reported 95.3% accuracy and an F1-score of 0.953.

## Comparison with Our Project

Our project evaluates six approaches under the same train, validation, and test split:

1. Logistic Regression
2. Linear SVM
3. XGBoost with linguistic features
4. BiLSTM
5. DistilBERT
6. Hybrid model

DistilBERT achieved the highest test accuracy of 99.39% and an F1-score of 99.33%.

The results demonstrate strong performance on our processed test split. However, direct comparison with published results should be interpreted carefully because preprocessing, data splitting, and experimental settings may differ.

## Research Contribution

The main contribution of this project is a comparative experimental evaluation of traditional machine learning, linguistic feature-based learning, recurrent neural networks, transformer models, and a hybrid architecture using a common evaluation protocol.

## References

1. Verma, P. K., Agrawal, P., Amorim, I., & Prodan, R. (2021). WELFake: Word Embedding Over Linguistic Features for Fake News Detection. IEEE Transactions on Computational Social Systems, 8(4), 881–893. https://doi.org/10.1109/TCSS.2021.3068519

2. Hu, L., Wei, S., Zhao, Z., & Wu, B. (2022). Deep learning for fake news detection: A comprehensive survey. AI Open. https://doi.org/10.1016/j.aiopen.2022.09.001

3. Enhancing fake news detection with transformer-based deep learning: A multidisciplinary approach. PLOS ONE (2025). https://doi.org/10.1371/journal.pone.0330954
