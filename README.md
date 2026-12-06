# IMDB SimpleRNN Sentiment Analysis Project

A Streamlit app that classifies IMDb movie reviews as positive or negative using a SimpleRNN model.

## Features

- Enter a review in the Streamlit interface and get a sentiment prediction.
- View the model's prediction score.
- Includes notebooks for embedding, model training, and prediction.
- Uses a saved Keras model: `simple_rnn_imdb.h5`.

## Project files

- `main.py` — Streamlit application.
- `simple_rnn_imdb.h5` — trained model used by the app.
- `1_embedding.ipynb` — embedding exploration.
- `2_simplernn.ipynb` — model training.
- `3_prediction.ipynb` — prediction example.
- `requirements.txt` — Python dependencies.

## Setup

Use Python and PowerShell from the project directory:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If PowerShell prevents environment activation, run the commands below without activating it:

```powershell
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## Run the app

```powershell
streamlit run main.py
```

Streamlit will print a local URL to open in your browser. The IMDb word index may need to download the first time the app runs.

## Notes

This is an educational sentiment-analysis project. Predictions are model outputs and may not always match a reader's interpretation of a review.
