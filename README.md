# HDI Tier Prediction Project

This project predicts a country's Human Development Index (HDI) tier using four raw development indicators:
- life expectancy
- mean years of schooling
- expected years of schooling
- gross national income per capita (GNI PPP)

## Files

- `generate_dataset.py`: builds a synthetic country dataset and computes true HDI/tier using UNDP formulas.
- `data/countries_dataset.csv`: generated dataset.
- `train_model.py`: trains logistic regression and random forest classifiers, saves the best model, and generates evaluation figures.
- `models/hdi_classifier.joblib`: serialized classifier + label encoder.
- `hdi_explorer.html`: interactive browser-based HDI calculator and predictor.
- `app.py`: lightweight Flask backend exposing the explorer and prediction API.
- `requirements.txt`: Python dependencies.

## Setup

1. Create a virtual environment.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
``` 

2. Install dependencies.

```powershell
pip install -r requirements.txt
```

## Generate the dataset

```powershell
python generate_dataset.py
```

## Train the model

```powershell
python train_model.py
```

## Run the web app

```powershell
python app.py
```

Then open `http://127.0.0.1:5000` in your browser.

## Notes

- `app.py` serves `hdi_explorer.html` and an API endpoint at `/api/predict`.
- The explorer now requests the classifier prediction from the backend.
- The dataset and training scripts now use relative project paths for portability.
