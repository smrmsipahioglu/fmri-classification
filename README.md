# fMRI Similarity Classification with PCA, K-Means and SVM

Classifies 63 patients into three groups from the similarity of activation signals between brain regions.

MSc term project, Introduction to Medical Data Analysis, Istanbul Medipol University.

## Data

Each patient has a 100×100 symmetric similarity matrix. The upper triangle gives 4,950 values per patient. The three groups are close to balanced (21, 22 and 20 patients).

The files contain only row numbers, similarity values and group numbers, with no names, ages or other personal details. They are for study purposes only:

| File | Content |
|---|---|
| `corrMatrix_fmri.csv` | One row per patient: an index column and 4,950 similarity values |
| `labels_fmri.csv` | Index column and `Group` (0, 1, 2) |

## Method

1. **PCA:** reduce the 4,950 values to two components
2. **K-Means:** group the patients into three clusters on those components
3. **Features:** add the cluster number to the original 4,950 values
4. **SVM:** train a linear support vector machine
5. **Evaluation:** five test sizes from 10% to 20%, each with 10 different random splits

## Results

| Test size | Mean accuracy | Lowest | Highest |
|---|---|---|---|
| 10% | 0.59 | 0.29 | 0.86 |
| 12.5% | 0.56 | 0.38 | 0.75 |
| 15% | 0.60 | 0.40 | 0.70 |
| 17.5% | 0.58 | 0.42 | 0.75 |
| 20% | 0.60 | 0.46 | 0.69 |

Mean accuracy is about 0.59, compared with about 0.33 for guessing among three groups. The values carry some information about the groups, but not enough for clinical use.

## Limitations

- With 63 patients, a test set holds only 7 to 13 people, so one split can look very good or very poor. The average matters more than the best score.
- PCA and K-Means are fitted on all patients before the split. They do not use the group labels, but a stricter design would fit them on the training patients only.
- Splits are not stratified by group.

## How to run

Tested with Python 3.13 and scikit-learn 1.9.

```bash
pip install -r requirements.txt
jupyter notebook fmri_svm_classification.ipynb
```

## Next steps

- Use repeated stratified cross-validation
- Compare with a neural network on the same splits
- Test on a larger patient group
