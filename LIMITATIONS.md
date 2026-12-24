# Limitations and Future Work

## Limitations

Despite the strong experimental results, the proposed system has several limitations.

### Dataset Dependency
The models were trained and evaluated on the WELFake dataset. Their performance on news from other sources or different time periods has not yet been verified.

### Dataset Bias
The dataset may contain source-specific patterns, duplicated information, or linguistic biases that influence classification performance.

### Generalization
The high DistilBERT test performance does not guarantee the same accuracy on real-world news outside the dataset.

### Computational Requirements
Transformer-based models require more computational resources than traditional machine learning algorithms.

### Hybrid Model Performance
The Hybrid model did not outperform DistilBERT in this experiment. Its feature combination and training strategy require further investigation.

## Future Work

Future improvements may include:

- Testing the models on independent external datasets.
- Evaluating performance on newly published news.
- Applying cross-dataset validation.
- Improving linguistic feature selection.
- Optimizing the Hybrid architecture.
- Investigating explainable AI methods.
- Reducing transformer inference time and computational cost.

## Final Remark

The current results are promising, but additional experiments are necessary to establish the reliability and generalization ability of the proposed system.
