# Phishing URL Detection

This repository contains `MLproject.ipynb`, a machine learning notebook for detecting phishing URLs.

## Overview

The notebook builds a phishing-URL classifier from the PhiUSIIL dataset and walks through the full workflow:

- loading and inspecting the dataset
- cleaning and preparing features
- comparing multiple models
- tuning the best model
- saving the trained artifacts for reuse

The project is aimed at lightweight inference, including possible use in a browser-extension backend or small API service.

## Project Contents

- `MLproject.ipynb` - end-to-end training notebook
- `README.md` - project documentation

## Dataset

The notebook expects the PhiUSIIL phishing URL dataset.

Expected path in the notebook:

```text
/content/PhiUSIIL_Phishing_URL_Dataset.csv
```

If you run the notebook locally, update that path to match your machine.

## What The Notebook Does

1. Loads the dataset and inspects the first rows, data types, and class balance.
2. Removes non-modeling columns and prepares the label column.
3. Selects useful features to keep the model lightweight.
4. Splits the data into train and test sets.
5. Trains and evaluates multiple models:
   - Logistic Regression
   - Random Forest
   - XGBoost
6. Compares metrics such as:
   - accuracy
   - precision
   - recall
   - F1-score
   - ROC-AUC
   - confusion matrix
7. Tunes Logistic Regression with `GridSearchCV` using recall as the optimization target.
8. Saves the final model and selected features with `joblib`.

## Key Files Produced

The notebook writes these artifacts:

- `phishing_detection_model.joblib`
- `selected_features.joblib`

## Requirements

The notebook uses common Python data science libraries, including:

- `pandas`
- `numpy`
- `scikit-learn`
- `xgboost`
- `joblib`
- `matplotlib`
- `seaborn`

If you open the notebook in Colab, most of these can be installed with `pip` if they are not already available.

## Quick Start

### In Google Colab

1. Open `MLproject.ipynb` in Colab.
2. Upload `PhiUSIIL_Phishing_URL_Dataset.csv` to the Colab runtime or mount Google Drive.
3. Make sure the CSV path matches the path used in the notebook.
4. Run the cells from top to bottom.

### Locally

1. Create and activate a virtual environment.
2. Install the dependencies.
3. Place the dataset somewhere accessible.
4. Update the CSV path in the notebook.
5. Run the notebook in Jupyter.

Example setup:

```bash
python -m venv .venv
source .venv/bin/activate
pip install pandas numpy scikit-learn xgboost joblib matplotlib seaborn jupyter
jupyter notebook
```

## Example Workflow

```python
import joblib

model = joblib.load("phishing_detection_model.joblib")
features = joblib.load("selected_features.joblib")
```

The notebook also includes a prediction flow for loading the saved model and scoring new samples.

## Model Notes

The notebook reports very strong performance on the dataset, including perfect scores for some models.

That is useful for experimentation, but it also means you should be careful about:

- data leakage
- overfitting
- whether the test split truly reflects real-world URLs

## Raw URL Prediction Caveat

The notebook contains a placeholder `extract_features_from_raw_url` function near the end.

That function is not a complete production feature extractor yet. For real deployment, the raw URL feature engineering must exactly match the feature pipeline used during training.

## Limitations

- This is a notebook-first project, not a packaged application.
- The saved model is only as good as the feature extraction used at inference time.
- A browser extension or API should include the same preprocessing steps used during training.

## Suggested Next Steps

- convert the notebook into a reproducible training script
- add a dedicated inference script for new URLs
- store requirements in `requirements.txt`
- validate the raw-URL feature extraction pipeline end to end

## License

No license file is currently included in the repository.
