Elian Alkoutami

# Predicting Formula 1 podium finishes

Before a Formula 1 race starts, can we predict which drivers will finish in the top three? Starting position is the obvious answer. This project asks whether anything else known before the race, like a driver's recent form, their experience and their team's recent results, adds to it.

It is a binary classification problem. Each row is one driver in one race, and the label is 1 if that driver finished on the podium. I compared four models, trained on the 1950 to 2017 seasons and tested on 2018 to 2024.

## What I found

| Model | Threshold | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|---|
| A: logistic regression, grid only | 0.80 | 0.905 | 0.684 | 0.682 | 0.683 | 0.916 |
| B: logistic regression, all features | 0.85 | 0.897 | 0.658 | 0.653 | 0.655 | 0.931 |
| C: random forest | 0.80 | 0.900 | 0.650 | 0.727 | 0.686 | 0.936 |
| D: gradient boosting | 0.30 | 0.891 | 0.612 | 0.754 | 0.675 | 0.921 |
| Rule: podium if grid <= 3 | n/a | 0.905 | 0.684 | 0.682 | 0.683 | n/a |

The extra features improve how well the models rank drivers (ROC-AUC goes from 0.916 to 0.936), but once each model has a sensible decision threshold, a rule that says "starts in the top three" does about as well on F1 as the best model. The test set has only 447 podium finishes, so small differences in F1 are probably noise.

## Files

```
final-project-f1/
├── f1_podium.ipynb     the whole analysis, top to bottom
├── README.md
├── requirements.txt
├── .gitignore
└── kaggle-f1/          the data (not in this repo, see below)
```

## How to run it

1. Download the [Formula 1 World Championship dataset](https://www.kaggle.com/datasets/rohanrao/formula-1-world-championship-1950-2020) from Kaggle (a free account is needed). Unzip it into a folder called `kaggle-f1` next to the notebook. The notebook uses three files: `results.csv`, `races.csv` and `status.csv`.
2. Install the packages: `pip install -r requirements.txt`
3. Start Jupyter, open `f1_podium.ipynb`, and choose Restart and Run All. It should take a minute or two.

The data is left out of the repo on purpose, because the files are large and are already available on Kaggle.

## How it works

- **Cleaning.** About 1,500 rows are drivers who never started (did not qualify, did not prequalify, or withdrew). They are dropped. The 130 rows with a grid position of 0 that did race are kept, flagged, and moved to the back of the grid.
- **Features.** Eight inputs: grid position, a grid-zero flag, the driver's number of earlier races and podiums, the driver's podium rate and average finish over the last five races, and the same two form measures for the team. Everything is calculated from earlier races only, so no row sees its own result.
- **Split.** Training is 1950 to 2017 and testing is 2018 to 2024. The last three training years (2015 to 2017) are held out as a validation set for choosing thresholds.
- **Models.** Logistic regression (grid only, and all features), a random forest, and gradient boosting, all from scikit-learn. Settings are first guesses and were not tuned.
- **Thresholds.** Each model's cutoff is chosen for the best F1 on the validation years, then used once on the test set.
- **Extras.** A "top three on the grid" rule as a baseline, ROC curves, the forest's feature importances, and a look at where the forest makes mistakes.

## Limitations

- Only grid position and past results are used. Qualifying, weather and circuit characteristics are not, and they would probably help, especially for drivers who start far back after a penalty.
- The form window (five races) and the model settings were not tuned.
- Thresholds were chosen on three validation seasons, which is a small sample, and each was picked using a model trained on 1950 to 2014 rather than the final model.
- Results come from a single run. There are no repeated experiments or confidence intervals.

## Credit

Data: Rao, Rohan. *Formula 1 World Championship (1950 - 2024)*. Kaggle. Libraries: pandas, NumPy, scikit-learn and matplotlib.