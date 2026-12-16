# Amazon Review Text Mining

Predicts the star rating (1–5) of an Amazon product review from its text, comparing Naïve Bayes, k-NN, logistic regression, a CNN, an LSTM and a fine-tuned DistilBERT.

Test results on 8,298 reviews, with duplicate reviews removed before splitting:

| Model | Accuracy | Macro F1 | Within 1 star |
|---|---|---|---|
| Always predict 5 stars (baseline) | 0.541 | 0.140 | 0.748 |
| Naïve Bayes | 0.542 | 0.143 | 0.748 |
| k-NN (k = 9) | 0.585 | 0.344 | 0.834 |
| Logistic regression | 0.640 | 0.508 | 0.921 |
| CNN | 0.661 | 0.488 | 0.925 |
| LSTM | 0.641 | 0.444 | 0.910 |
| DistilBERT | 0.705 | 0.562 | 0.959 |

## Running it

The dataset is not included. Put a file named `dataset.csv` next to the notebook with two columns: `Score` (1–5) and `Text` (the review).

```bash
pip install -r requirements.txt
```

Then run `Amazon_Text_Mining.ipynb` from top to bottom (tested with Python 3.12 on an Apple M2). Trained models are saved to `models/`.

The DistilBERT section is optional. It downloads about 270 MB and takes about 30 minutes on an M2; the rest of the notebook runs without it.
