# Clinical Multi-Expert Ensemble for PBC Mortality Risk Prediction

This repository contains the Python implementation and experimental results for three-year mortality risk prediction in primary biliary cholangitis (PBC).

## Study overview

* Cohort: 418 patients, 17 clinical predictors.
* Prediction horizon: 1,095 days.
* Models: six individual classifiers and three ensemble configurations.
* CMEE combines logistic regression, random forest, extra trees and five-feature clinical logistic regression using equal-weighted probability fusion.
* Evaluation: five-fold outer and three-fold inner cross-validation, with auxiliary feature masking at 0%, 15%, 30%, 45% and 60%.
* Metrics: inverse probability of censoring weighting (IPCW) Brier score, AUC, accuracy, recall, F1-score and Matthews correlation coefficient.
* Uncertainty: 2,000 paired patient-level bootstrap repetitions.

The notebook includes exploratory analysis, fold-specific preprocessing, model training, ensemble optimization, robustness experiments, calibration and comparative performance analysis.

## Repository structure

```text
Cirrhosis\_CMEE.ipynb
README.md
requirements.txt
.gitignore
figures/
tables/
```

## Dataset

Download `cirrhosis.csv` from the [Cirrhosis Prediction Dataset on Kaggle](https://www.kaggle.com/datasets/fedesoriano/cirrhosis-prediction-dataset) and place it in the repository root. The dataset is not bundled. The notebook also accepts `cirrhosis(1).csv` or a Kaggle input directory.

## Running the notebook

Use Python 3.11 or later (the supplied notebook records Python 3.13.5).

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Open `Cirrhosis\_CMEE.ipynb`, select a Python kernel and run all cells in order from the repository root. Figures and CSV tables are written to their respective folders.

## Results

The supplied executed notebook reports the following scenario-averaged metrics:

|Model|AUC|IPCW Brier|Accuracy|Recall|F1|MCC|
|-|-:|-:|-:|-:|-:|-:|
|CMEE|0.8892|0.0994|0.8064|0.8746|0.6423|0.5585|
|Optimized weighted ensemble|0.8888|0.0984|0.7946|0.8528|0.6227|0.5312|
|Random forest|0.8883|0.1003|0.8157|0.8129|0.6368|0.5438|

CMEE ranks first in AUC, recall, F1 and MCC; the optimized weighted ensemble ranks first in Brier score. Evaluation is internal to the historical cohort and does not constitute external clinical validation.

## Output files

* `figures/`: 16 PNG plots from the supplied executed notebook.
* `tables/`: 16 aggregate CSV tables extracted from displayed notebook outputs (rounded to their displayed precision). Running the notebook exports tables at their computed precision.
* Key results: `tables/expanded\_model\_comparison.csv`, `tables/auc\_by\_mask.csv`, `tables/robustness.csv`, and `tables/uncertainty.csv`.



