# Vitamin Deficiency & Food Recommendation System

A machine learning–based web application that detects vitamin deficiencies from user-provided vitamin levels and recommends suitable foods to help improve nutrition.

## Overview
Users input their vitamin level data through the web interface, and the system predicts likely deficiencies and suggests a personalized, health-focused diet plan to address them.

## Tech Stack
- **Language:** Python
- **ML Libraries:** scikit-learn, Pandas, NumPy
- **Web Framework:** Flask
- **Frontend:** HTML, CSS
- **Database:** MySQL (see `db.sql`)

## Machine Learning Models Used
- Random Forest
- K-Nearest Neighbors (KNN)
- Decision Tree
- Logistic Regression

Model performance was compared across these algorithms to select the best-performing one for deficiency prediction.

## Project Structure
```
├── app.py              # Flask application entry point
├── model.py             # ML model training/prediction logic
├── clas_new.py           # Classification helper module
├── database.py           # Database connection handling
├── db.sql                # Database schema
├── VITAMINDATASET.xlsx    # Training dataset
├── recommend.xlsx         # Food recommendation mapping
├── templates/             # HTML pages
└── static/                # CSS, JS, images
```

## How to Run
1. Clone the repository
   ```bash
   git clone https://github.com/anil67-cmd/vitamin-deficiency-food-recommendation-system.git
   cd vitamin-deficiency-food-recommendation-system
   ```
2. Install dependencies
   ```bash
   pip install flask pandas numpy scikit-learn openpyxl mysql-connector-python
   ```
3. Set up the database using `db.sql`
4. Run the app
   ```bash
   python app.py
   ```
5. Open `http://localhost:5000` in your browser

## Author
Gadela Anil Kumar
