# House Price Prediction using Machine Learning, Flask, FastAPI, and REST APIs

## Project Overview

This project trains a machine-learning model to estimate house values using the **California Housing dataset** from Scikit-learn. The trained model is saved and served through two REST API implementations:

- **Flask API** — `http://127.0.0.1:5001`
- **FastAPI** — `http://127.0.0.1:8000`

Both APIs use the same saved model and accept the same eight input features. This project demonstrates model training, model persistence, REST API development, JSON requests and responses, endpoint testing, and input validation.

> **Dataset note:** The California Housing target is measured in units of USD 100,000. This is a learning project, not a real property valuation service. Its outputs are not Indian property prices and should not be used for buying, selling, lending, or investment decisions.

## Technologies Used

- Python
- NumPy and Pandas
- Scikit-learn
- Random Forest Regressor
- Joblib
- Flask
- FastAPI and Pydantic
- Uvicorn
- Requests
- Jupyter Notebook / Google Colab

## Dataset and Features

The notebook uses `fetch_california_housing(as_frame=True)` from Scikit-learn. The dataset is fetched automatically the first time it is requested; an internet connection may be required for the initial download.

| Feature | Description |
|---|---|
| `MedInc` | Median income in the block group |
| `HouseAge` | Median house age |
| `AveRooms` | Average rooms per household |
| `AveBedrms` | Average bedrooms per household |
| `Population` | Block-group population |
| `AveOccup` | Average household occupancy |
| `Latitude` | Geographic latitude |
| `Longitude` | Geographic longitude |

The target column is `MedHouseVal`, measured in units of **$100,000**.

## Project Structure

After running the notebook cells that create the API files and save the model, the project should look similar to this:

```text
House_Price_Prediction/
├── House_Price_Prediction_Flask_FastAPI.ipynb
├── README.md
├── requirements.txt
└── house_price_api_project/
    ├── house_price_model.joblib
    ├── flask_app.py
    ├── fastapi_app.py
    ├── flask.log
    └── fastapi.log
```

The log files are generated when the servers are started. They are not required to run the APIs.

## Installation

### 1. Clone or download the project

```bash
git clone YOUR_REPOSITORY_URL
cd YOUR_REPOSITORY_FOLDER
```

Alternatively, download the repository ZIP and extract it.

### 2. Create and activate a virtual environment (recommended)

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**macOS / Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the notebook

```bash
jupyter notebook
```

Open `House_Price_Prediction_Flask_FastAPI.ipynb` and run the cells in order. The notebook trains the model, saves `house_price_model.joblib`, and writes the Flask and FastAPI application files into `house_price_api_project/`.

**Important:** The model file must exist at `house_price_api_project/house_price_model.joblib` before starting either API.

## Running the Flask API

Open a terminal in the project root and run:

```bash
python -m flask --app house_price_api_project/flask_app.py run --host 127.0.0.1 --port 5001
```

Flask endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | API welcome message |
| GET | `/health` | API health check |
| POST | `/predict` | Predict a house value |

Base URL: `http://127.0.0.1:5001`

## Running FastAPI

Open a **second terminal** in the project root and run:

```bash
python -m uvicorn fastapi_app:app --app-dir house_price_api_project --host 127.0.0.1 --port 8000
```

FastAPI endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | API welcome message |
| GET | `/health` | API health check |
| POST | `/predict` | Predict a house value |

Base URL: `http://127.0.0.1:8000`

Interactive API documentation:

- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`

These local URLs are accessible while the corresponding server is running on your computer.

## Example Prediction Request

Send a POST request to either API's `/predict` endpoint with this JSON body:

```json
{
  "MedInc": 5.0,
  "HouseAge": 20.0,
  "AveRooms": 5.0,
  "AveBedrms": 1.0,
  "Population": 1000.0,
  "AveOccup": 3.0,
  "Latitude": 34.05,
  "Longitude": -118.25
}
```

Python example using Requests (Flask):

```python
import requests

sample_house = {
    "MedInc": 5.0,
    "HouseAge": 20.0,
    "AveRooms": 5.0,
    "AveBedrms": 1.0,
    "Population": 1000.0,
    "AveOccup": 3.0,
    "Latitude": 34.05,
    "Longitude": -118.25
}

response = requests.post(
    "http://127.0.0.1:5001/predict",
    json=sample_house,
    timeout=30
)

print("Status:", response.status_code)
print("Prediction:", response.json())
```

For FastAPI, change the URL to `http://127.0.0.1:8000/predict`.

The response contains:

- `predicted_value_100k_usd`: predicted target in units of USD 100,000.
- `approximate_price_usd`: predicted value converted to USD.

The exact result depends on the trained model.

## Input Validation

The notebook also tests requests with missing features:

- Flask returns **HTTP 400** using custom validation.
- FastAPI returns **HTTP 422** through Pydantic request validation.

These are expected responses for incomplete request bodies.

## Flask vs FastAPI

| Feature | Flask | FastAPI |
|---|---|---|
| Framework style | Lightweight web framework | API-focused web framework |
| Input validation in this project | Manually implemented | Pydantic model |
| Interactive API docs | Not generated automatically by default | Built-in Swagger UI and ReDoc |
| Example local port | 5001 | 8000 |
| Prediction model | Same saved model | Same saved model |

Flask and FastAPI are two alternative ways to expose the same model as a REST API. They are both included here for learning and comparison; a deployed application would normally choose the framework that best fits its requirements.

## Evaluation

The notebook calculates these regression metrics on the test set:

- **MAE** — Mean Absolute Error
- **RMSE** — Root Mean Squared Error
- **R²** — Coefficient of Determination

Refer to the notebook output for the actual scores from your run.

## Limitations and Future Improvements

- Replace the California Housing dataset with a suitable, licensed Indian real-estate dataset for an India-focused prediction project.
- Add more property features, such as carpet area, bedrooms, bathrooms, property type, and locality, when supported by the dataset.
- Add stronger input validation and sensible feature-range checks.
- Add automated tests for the model and API endpoints.
- Add logging, authentication, rate limiting, and production deployment configuration before exposing an API publicly.
- Monitor model performance and retrain when the underlying property market or data distribution changes.

