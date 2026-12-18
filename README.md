# Ad Click Probability Prediction and Model Calibration

Binary classification of advertising impressions to estimate click probability. The project compares logistic regression and support vector classification, with an emphasis on feature selection and probability calibration.

## Data

50,000 advertising impressions with 34 columns, including the binary click target. The click rate is approximately 17.2%. The dataset is not included in this repository.

## Methodology

- Exploratory analysis and Phi_K association analysis
- Feature engineering, target encoding, one-hot encoding and scaling
- Filter and wrapper feature selection
- DummyClassifier baseline, logistic regression and SVC
- Stratified cross-validation and GridSearchCV
- Isotonic and sigmoid calibration; Brier Score, ECE and MCE
- Model serialization and prediction consistency check

## Results

| Metric | Baseline | Logistic regression | Threshold experiment |
|---|---:|---:|---:|
| PR-AUC | 0.172 | 0.374 | 0.374 |
| Precision | 0.00 | 0.60 | 0.33 |
| Recall | 0.00 | 0.10 | 0.54 |
| F1 | 0.00 | 0.17 | 0.41 |

The original logistic regression was selected without additional calibration. Its Brier Score was 0.1275 and ECE was 0.006. Additional calibration did not improve these two metrics.

## Limitations

The classification threshold was selected on the test set; threshold-dependent results therefore require independent validation. The model is not recommended for production in its current form. Saved notebook outputs contain hashed technical identifiers; their anonymization has not been independently verified.

## Usage

Install dependencies with `pip install -r requirements.txt` and open `ad_click_prediction.ipynb` in Jupyter. Access to the original dataset is required to reproduce the experiment.
