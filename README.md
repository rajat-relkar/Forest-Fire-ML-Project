
# Algerian Forest Fire Weather Index Prediction

## Overview
This project predicts the **Fire Weather Index (FWI)** — a numerical indicator of fire risk — using meteorological and environmental parameters from the **Algerian Forest Fires Dataset**.  
The project includes:
- **Exploratory Data Analysis (EDA) and Feature Engineering**
- **Model Training and Evaluation**
- A **Flask Web Application** for live predictions
- Deployment on **AWS Elastic Beanstalk**

---

## Dataset
**Dataset name:** Algerian Forest Fires Dataset  
**Source:** UCI Machine Learning Repository  

The dataset includes **244 samples** collected from two Algerian regions — **Bejaia** and **Sidi Bel-Abbès** — between **June and September 2012**.

| Feature | Description |
|----------|--------------|
| Temp | Temperature (°C) |
| RH | Relative Humidity (%) |
| Ws | Wind Speed (km/h) |
| Rain | Rainfall (mm) |
| FFMC | Fine Fuel Moisture Code |
| DMC | Duff Moisture Code |
| DC | Drought Code |
| ISI | Initial Spread Index |
| BUI | Buildup Index |
| FWI | Fire Weather Index (Target Variable) |

---

## Project Workflow

### 1. **Data Preprocessing and EDA**
- Cleaned missing and inconsistent data  
- Merged regional datasets  
- Encoded categorical features  
- Visualized correlations using heatmaps and pairplots  
- Removed multicollinear features  

### 2. **Model Training**
- Split data: 75% training / 25% testing  
- Applied scaling and normalization  
- Trained multiple regression models (e.g., Linear Regression, Random Forest, Ridge, Lasso)  
- Evaluated using metrics: **R², MAE, RMSE**  

### 3. **Model Selection and Serialization**
- Chose the best model (highest R² on test data)  
- Serialized model using `pickle` for Flask integration  

### 4. **Flask Web App**
- Flask web interface to input weather parameters  
- Model predicts **FWI value**  
- Displays result dynamically on the same page  

---

## Tech Stack
| Component | Technology |
|------------|-------------|
| Language | Python 3.x |
| Framework | Flask |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| ML Algorithms | Scikit-learn |
| Deployment | AWS Elastic Beanstalk |
| Model Serialization | Pickle |

---

## Project Structure
```
Algerian-Forest-Fire-Prediction/
│
├── notebooks/
│   └── EDA And FE Algerian Forest Fires.ipynb     # Data analysis&feature engineering                                
|   └── Model Training.ipynb                        # Model building and evaluation
|
├── application.py                                  # Flask web app
|
├── templates/
│   └── home.html                                   # HTML form for prediction
|   └── index.html  
|                               
├── models/
│   └── ridge.pkl                                   # Trained regression model
│   └── scaler.pkl     
|                                                                   
├── requirements.txt                                # Dependencies
└── README.md                                       # Project documentation
```

---

## Local Setup

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/Algerian-Forest-Fire-Prediction.git
cd Algerian-Forest-Fire-Prediction
```

### 2. Create and Activate Virtual Environment
```bash
python -m venv venv
venv\Scripts\activate      # On Windows
source venv/bin/activate     # On Linux/Mac
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Run Flask App
```bash
python app.py
```
Visit: `http://127.0.0.1:5000`

---

## AWS Elastic Beanstalk Deployment

### 1. Install the EB CLI
```bash
pip install awsebcli --upgrade
```

### 2. Initialize Elastic Beanstalk
```bash
eb init -p python-3.8 Algerian-Forest-Fire-Prediction
```

### 3. Create Environment and Deploy
```bash
eb create forestfire-env
eb deploy
```

### 4. Open the App
```bash
eb open
```

<!-- Your Flask app will now be live on an AWS URL like:
```
http://forest-fire-ml-project-env.eba-wfj8qupy.eu-north-1.elasticbeanstalk.com/
``` -->

---

## Example Input and Output

**Input (via web form):**
```
Temp = 30°C
RH = 45%
Ws = 15 km/h
Rain = 0 mm
FFMC = 85
DMC = 25
DC = 150
ISI = 5
BUI = 50
```

**Predicted Output:**
```
Fire Weather Index (FWI) = 18.72
```

---

## Results Summary
| Model | R² Score | RMSE | MAE |
|--------|-----------|-------|------|
| Linear Regression | 0.92 | 1.87 | 1.25 |
| Random Forest Regressor | 0.96 | 1.12 | 0.79 |
| Ridge Regression | 0.91 | 2.05 | 1.32 |

**Best Model:** Random Forest Regressor  

---
