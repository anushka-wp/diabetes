# Diabetes prediction

Can eight simple health measurements predict diabetes? This notebook cleans a dataset of 768 patient records and trains a k-nearest neighbours (KNN) model to find out.

## Results

| Measure | Score | Neighbours (k) |
|---|---|---|
| Best accuracy on the test set | 81.77% | 13 |
| Best average accuracy in 5-fold cross-validation | 77.1% | 18 |

The first score is the best of 15 models compared on the same test set, so it is a little optimistic. The cross-validated score is the fairer guide to how the model would do on new patients.

## How it works

1. **Explore.** Pair plots, correlation heat maps and histograms.
2. **Clean.** Zeros in glucose, blood pressure, skin thickness, insulin and BMI are treated as missing, then filled with the mean or median depending on the skew of each column.
3. **Scale.** Features are standardised, because KNN compares distances.
4. **Train.** The data is split 75/25, and KNN is tried with k from 1 to 15.
5. **Evaluate.** Confusion matrix, ROC curve, and a grid search over k from 1 to 39.

## Files

- `diabetes.ipynb`: the full analysis with charts
- `diabetes.csv`: the data, with eight measurements and an `Outcome` column (1 means diabetes)

## Run it

```bash
pip install jupyter numpy pandas matplotlib seaborn scikit-learn missingno
```

```bash
jupyter notebook diabetes.ipynb
```

The notebook was written in 2020, so newer library versions may need small changes. Run the cells under "FillNa" before the plots that use `df_copy`.

This is a learning project, not medical advice.
