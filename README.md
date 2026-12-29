# Spam Classification

SMS spam and ham classification using text preprocessing, bag-of-words features and a scikit-learn pipeline. The original README identifies the UCI SMS Spam Collection as its data source.

**Status:** ML experiment.

## Problem and approach

A classical NLP pipeline is inexpensive, explainable at the feature level and does not require an LLM.

## Architecture / workflow

```text
SMS text → preprocessing → vectorization → classifier → spam / ham
```

## Advantages and trade-offs

A classical NLP pipeline is inexpensive, explainable at the feature level and does not require an LLM.

Evaluate precision, recall and false positives on a held-out dataset. No independently verified scores or automated suite are claimed.

## Repository structure

`spam_ham_pipeline.ipynb` — pipeline experiment; `Spamclassifier.py` — Python script; `smsspamcollection/` — dataset; `spam_classifier_joblib/` — saved artifact.

## Installation and usage

Use Jupyter and a compatible scikit-learn environment. Inspect the script and notebook before execution; retrain instead of loading untrusted serialized artifacts.

## Testing and benchmarks

Evaluate precision, recall and false positives on a held-out dataset. No independently verified scores or automated suite are claimed.

## License

No explicit license file was identified in the repository root.
