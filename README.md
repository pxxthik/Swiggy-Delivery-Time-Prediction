# Swiggy Delivery Time Prediction

An end-to-end ML project that predicts food delivery time (in minutes) using a **Stacking Regressor** (Random Forest + LightGBM), with a DVC pipeline and Flask web app.

## Demo

https://github.com/user-attachments/assets/Swiggy-Project.mp4

> [!TIP]
> If the video doesn't render above, [click here to watch](assets/Swiggy-Project.mp4).

## Tech Stack

- **ML**: scikit-learn, LightGBM
- **Pipeline**: DVC
- **Tracking**: MLflow + DagsHub
- **Web App**: Flask
- **Language**: Python

## Pipeline

```
data_cleaning → data_preparation → data_preprocessing → train → evaluation → register_model
```

## Setup

```bash
# clone the repo
git clone https://github.com/rraghu59015/Swiggy-Delivery-Time-Prediction.git
cd Swiggy-Delivery-Time-Prediction

# install dependencies
pip install -r requirements.txt

# run the pipeline
dvc repro

# start the web app
python app.py
```

The app runs at `http://localhost:5000`.

## Project Structure

```
├── src/
│   ├── data/              # data cleaning & preparation
│   ├── features/          # preprocessing (scaling, encoding)
│   └── models/            # training, evaluation, registration
├── notebooks/             # EDA & experiments
├── templates/             # Flask HTML
├── static/                # CSS & JS
├── models/                # saved model artifacts
├── dvc.yaml               # pipeline definition
├── params.yaml            # model hyperparameters
└── app.py                 # Flask application
```

## License

MIT
