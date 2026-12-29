
# FoodSense Malaysia
## Member 2 Technical Handover

### Completed Milestone

Preprocessing, Representation and Baseline

### Selected Baseline

Model: Logistic Regression - Unigram + Bigram

Validation Accuracy:
0.8595

Validation Macro F1:
0.6562

Validation Weighted F1:
0.8407

### Dataset Partitions

Training: 155126 reviews
Validation: 19391 reviews
Testing: 19391 reviews

Random State: 42

### Member 3 Instructions

1. Use the provided dataset partitions.
2. Preserve the Review_ID and Sentiment columns.
3. Use the training dataset for model development.
4. Use validation data for model selection.
5. Select appropriate text inputs and preprocessing
   for the advanced NLP model.
6. Compare advanced model validation performance
   against the baseline validation results.
7. Do not use Rating as a model input.
8. Do not tune models using the testing dataset.

### Member 4 Instructions

1. Use the shared testing dataset for final evaluation.
2. Evaluate the selected baseline and advanced model
   using consistent evaluation metrics.
3. Conduct comprehensive error analysis.
4. Discuss limitations and ethical considerations.
5. Integrate the selected NLP components.

### Baseline Usage

The selected baseline pipeline expects preprocessed
review text.

Use preprocessing.py to preprocess new raw reviews
before passing them to the baseline pipeline.

Load joblib files only from trusted project sources.

### Important Notes

All reported Member 2 performance results are based
on the validation dataset.

Sentiment labels are derived from star ratings and
may not always reflect actual textual sentiment.

The testing dataset has not been used for final
performance evaluation.

Advanced NLP modelling and final system integration
are outside the primary scope of Member 2.
