# SMM4H'24 Shared Task 5: Tweet Classification

Binary classification of tweets in which a parent reports that their child has a medical disorder.
TF-IDF + logistic regression baseline and fine-tuned RoBERTa-base.

## How to run
1. Open `smm4h_task5.ipynb` in Google Colab with a T4 GPU runtime.
2. Upload `train.tsv` and `val.tsv` (not included, as the data is private).
3. Run all cells in order.
4. Results are saved in `outputs/`.

Seed: 42. Package versions: see `requirements.txt`. Settings: see `run_config.json`.

## Results (held-out validation, positive-class F1)
- TF-IDF + LR: 0.491
- RoBERTa-base: 0.348

Note: the supplied tweet text was truncated to about 16 characters, which limits all scores.
