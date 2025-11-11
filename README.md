## Prediction of Indian Tropical Cyclones using Machine Learning

This project predicts the intensity grade of Indian Ocean tropical cyclones using supervised machine learning techniques. The dataset contains meteorological parameters recorded by IMD such as wind speed, pressure, C.I. number, pressure drop, latitude, longitude and time. The goal is to classify each instance into cyclone intensity grades (D, DD, CS, SCS, VSCS, etc.).

---

## Objective
The purpose of this work is to build a model that can assist in early cyclone intensity estimation using available atmospheric indicators. A reliable prediction approach can support early warning systems and disaster preparedness.

---

## Dataset
Two datasets were used:
- **Training dataset:** historical cyclone records with known intensity grades
- **Testing dataset:** unseen entries used to evaluate model performance

Both files include:
- Central Pressure (hPa)
- Maximum Sustained Wind (knots)
- Pressure Drop at Centre (hPa)
- Latitude & Longitude
- Time in UTC
- Cyclone intensity grade (label)

---

## Methodology

### 1. Data Preparation
- Loaded CSV files using pandas
- Handled missing values and cleaned irregular entries
- Converted categorical labels where necessary

### 2. Feature Selection
The following features were used for prediction:
- Central Pressure
- Maximum Sustained Surface Wind
- Pressure Drop
- Latitude and Longitude
- Time-based attributes

### 3. Models Trained
Multiple models were tested using Scikit-learn:
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

Each model was evaluated using:
- Accuracy Score
- Precision, Recall and F1-score (Classification Report)

### 4. Best Model
The **Random Forest Classifier** delivered the strongest performance and was selected as the final model.  
The notebook includes the full training process, prediction on test data and printed metrics.

Example of final model training:

```python
from sklearn.ensemble import RandomForestClassifier
rf = RandomForestClassifier(n_estimators=100, random_state=42)
rf.fit(X_training, Y_training)
y_pred = rf.predict(X_testing)
