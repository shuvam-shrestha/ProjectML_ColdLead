# ColdLead — ML-Powered Lead Conversion Intelligence

**Turning cold leads into informed business decisions through predictive analytics.**

ColdLead is a machine learning-powered lead conversion prediction system designed to help businesses evaluate potential customers, identify promising sales opportunities, and make more informed decisions about where to focus their sales efforts.

The application uses historical business and sales-related attributes to estimate the likelihood of a lead converting into a customer. It combines predictive modelling with an interactive web application, making machine learning insights more accessible to business users.

---

## 1. The Business Problem

Sales teams often work with a large number of potential customers, but not every lead has the same likelihood of conversion.

Without data-driven prioritisation, sales representatives may spend considerable time pursuing leads with relatively low conversion potential while overlooking more promising opportunities.

ColdLead addresses this challenge by applying machine learning to historical lead information and generating conversion predictions based on relevant business characteristics.

**The objective is to help businesses:**
- Identify leads with higher conversion potential.
- Prioritise sales efforts using predictive insights.
- Understand how business and sales attributes relate to conversion outcomes.
- Support more informed sales planning and resource allocation.

## 2. How It Works

The project follows an end-to-end machine learning workflow:

1. **Data Preparation:** Prepare historical lead and business data for machine learning.
2. **Exploratory Data Analysis:** Examine data distributions, relationships and relevant patterns.
3. **Feature Engineering:** Develop meaningful predictive variables from business and sales attributes.
4. **Model Development:** Train and evaluate multiple classification algorithms.
5. **Model Selection:** Compare model performance using classification metrics.
6. **Prediction:** Integrate the selected trained model into a Flask API.
7. **User Interface:** Provide an interactive frontend for entering lead information and receiving predictions.

## 3. Machine Learning Approach

The project explores multiple classification algorithms to identify suitable approaches for lead conversion prediction.

**Models evaluated:**
- CatBoost
- LightGBM
- XGBoost
- Logistic Regression
- Random Forest
- Support Vector Classifier (SVC)

### Model Evaluation

The following results are recorded in the model comparison output:

| Model | ROC-AUC | F1-Score | Precision | Recall |
|---|---:|---:|---:|---:|
| CatBoost | 0.6873 | 0.6555 | 0.5891 | 0.7390 |
| LightGBM | 0.6814 | 0.6620 | 0.5899 | 0.7548 |
| XGBoost | 0.6807 | 0.6186 | 0.5859 | 0.6555 |
| Logistic Regression | 0.6628 | 0.7083 | 0.5745 | 0.9235 |
| Random Forest | 0.6621 | 0.6037 | 0.5780 | 0.6319 |
| SVC | 0.6568 | 0.7107 | 0.5747 | 0.9309 |

*Note: These are the recorded model comparison results. The best-performing model depends on the evaluation metric and business objective.*

### Prediction Strategy

The current Flask application loads a serialized Random Forest model and applies a probability threshold of **0.461** to determine the predicted class.

The application returns one of two outcomes:

- **High Conversion Potential:** Predicted probability meets or exceeds the classification threshold.
- **Low Conversion Potential:** Predicted probability falls below the threshold.

The probability is also returned as a percentage to provide additional context.

## 4. Input Features

The prediction API uses business and sales-related attributes, including:

| Feature | Description |
|---|---|
| Revenue | Company's reported revenue |
| Employees | Number of employees |
| Sales Agent | Sales representative associated with the lead |
| Product | Product associated with the opportunity |
| Sector | Industry or business sector |
| Office Location | Company's office location |
| Company Age | Age of the company |
| Manager | Associated sales manager |
| Product Series | Product series classification |
| Sales Price | Sales price associated with the opportunity |
| Regional Office | Regional sales office |
| Engagement Date | Used to calculate deal duration |

Additional engineered features include revenue logarithm, employee logarithm, revenue per employee and deal duration.

## 5. Technology Stack

| Component | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn, CatBoost |
| Model Persistence | Joblib |
| Backend API | Flask, Flask-CORS |
| Frontend | React, TypeScript, Vite |
| UI Components | Tailwind CSS, shadcn/ui |
| Data Visualisation | Matplotlib, Seaborn |
| Containerisation | Docker |

## 6. Project Architecture

```text
ColdLead/
│
├── Data/
│   └── Historical lead datasets
│
├── lead-compass/
│   └── React + TypeScript frontend
│
├── catboost_info/
│
├── ml_final.ipynb
│   └── Model development and evaluation
│
├── app.py
│   └── Flask API and prediction logic
│
├── random_forest_lead_conversion_model.pkl
│   └── Trained prediction model
│
├── model_comparison_results.csv
│   └── Model evaluation results
│
├── requirements.txt
│
├── Dockerfile
│
└── README.md
```

## 7. Getting Started

### Prerequisites

Make sure you have installed:

- Python 3.11 or later
- Node.js 18 or later
- npm
- Docker (optional, for containerised deployment)

### Option 1: Run with Docker

**Step 1. Clone the repository**

```bash
git clone https://github.com/shuvam-shrestha/ProjectML_ColdLead.git
cd ProjectML_ColdLead
```

**Step 2. Build the Docker image**

```bash
docker build -t coldlead .
```

**Step 3. Run the application**

```bash
docker run -p 8000:8000 coldlead
```

The application will be available at:

```text
http://localhost:8000
```

### Option 2: Run Locally

**Step 1. Clone the repository**

```bash
git clone https://github.com/shuvam-shrestha/ProjectML_ColdLead.git
cd ProjectML_ColdLead
```

**Step 2. Set up the Python environment**

```bash
python -m venv venv
source venv/bin/activate
```

On Windows:

```bash
venv\Scripts\activate
```

**Step 3. Install Python dependencies**

```bash
pip install -r requirements.txt
```

**Step 4. Build the frontend**

```bash
cd lead-compass
npm install
npm run build
```

Copy the generated `dist` directory into the backend's `static` directory, then return to the project root.

**Step 5. Start the Flask application**

```bash
python app.py
```

Open `http://localhost:8000` in your browser.

## 8. API Endpoints

The Flask backend exposes the following endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/` | API information and status |
| GET | `/api/meta` | Retrieve available dropdown options |
| POST | `/api/predict` | Generate a lead conversion prediction |

### Example Prediction Request

```http
POST /api/predict
Content-Type: application/json
```

```json
{
  "revenue": 5000000,
  "employees": 250,
  "sales_agent": "Boris Faz",
  "product": "GTX Plus Pro",
  "sector": "software",
  "office_location": "Germany",
  "company_age": 12,
  "manager": "Celia Rouche",
  "series": "GTX",
  "sales_price": 25000,
  "regional_office": "Central",
  "engage_date": "2026-01-01"
}
```

### Example Prediction Response

```json
{
  "prediction": 1,
  "label": "High Conversion Potential",
  "probability": 72.45
}
```

*The example values illustrate the API structure and are not a verified prediction from the deployed model.*

## 9. Future Improvements

Potential directions for further development include:

- Explainable AI using SHAP to understand the factors influencing individual predictions.
- Lead ranking and prioritisation based on predicted conversion probability.
- Sales performance analytics and interactive dashboards.
- Model monitoring and periodic retraining.
- Improved probability calibration and threshold optimisation.
- Integration with CRM platforms to support sales workflows.

## 10. Project Objective

ColdLead demonstrates how machine learning can bridge the gap between business decision-making and predictive analytics.

Rather than treating every lead equally, the system explores how historical data can support more informed sales prioritisation and help organisations make better use of their sales resources.

---

**Developed by [Shuvam Shrestha](https://github.com/shuvam-shrestha)**

[GitHub Repository](https://github.com/shuvam-shrestha/ProjectML_ColdLead)
