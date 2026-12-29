# Spam Classification

SMS spam and ham classification using text preprocessing, bag-of-words features and a scikit-learn pipeline. Dataset: UCI SMS Spam Collection.

## Implemented capabilities

- Developed an SMS spam classification pipeline using bag-of-words features and scikit-learn.
- Implemented text preprocessing, classification and model serialization.

## Architecture / workflow

```text
SMS text → preprocessing → vectorization → classifier → spam / ham
```

## Advantages and trade-offs

Evaluate precision, recall and false positives on held-out data.

## Repository structure

`spam_ham_pipeline.ipynb` — pipeline experiment; `Spamclassifier.py` — Python script; `smsspamcollection/` — dataset; `spam_classifier_joblib/` — saved artifact.

## Installation and usage

Use Jupyter and a compatible scikit-learn environment. Inspect the script and notebook before execution; retrain instead of loading untrusted serialized artifacts.
