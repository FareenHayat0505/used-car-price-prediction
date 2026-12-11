# 🚗 Used Car Price Prediction

A Machine Learning project focused on estimating used car prices using historical CarDekho listings. The project explores how vehicle characteristics influence selling prices and builds predictive models to generate price estimates and uncertainty ranges.

## 📌 Project Overview

The objective is to develop a data-driven approach to estimate the selling price of used cars based on their listing attributes.

The project covers the complete machine learning workflow, from data exploration and preprocessing to model development, evaluation and prediction analysis.

## 🎯 Key Features

- Data cleaning and preprocessing
- Exploratory data analysis (EDA)
- Feature engineering and categorical grouping
- Machine learning model comparison
- 5-fold cross-validation
- Used car price prediction
- Price range estimation using historical model errors
- Feature contribution analysis
- Comparable vehicle price analysis

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas | Data manipulation |
| NumPy | Numerical computations |
| Scikit-learn | Machine learning and model evaluation |

## ⚙️ Project Workflow

**1. Data Cleaning & Preprocessing**
- Inspected data types, missing values and duplicate records.
- Removed exact duplicate listings.
- Excluded test-drive vehicles from the modelling dataset.

**2. Feature Engineering**
- Extracted vehicle brand and model family.
- Calculated vehicle age.
- Applied logarithmic transformation to kilometres driven.
- Grouped infrequent categories to handle rare values.

**3. Model Development**

Implemented and compared the following approaches:

- Brand Median Baseline
- Ridge Regression
- HistGradientBoosting Regressor
- Random Forest Regressor (initial model exploration)

**4. Model Evaluation**

Used 5-fold cross-validation to evaluate model performance.

Evaluation metrics:
- R² Score
- Mean Absolute Error (MAE)

**5. Price Prediction & Analysis**

- Generated estimated selling prices.
- Created price segments based on predicted values.
- Calculated estimated 80% prediction ranges using historical model errors within each price segment.
- Analysed feature contributions to understand prediction behaviour.
- Compared predictions against similar vehicle listings.

## 📊 Project Outputs

| File | Description |
|---|---|
| `predictions_locked.csv` | Predicted prices, estimated ranges and comparable listing information |
| `cards_csv.csv` | Structured prediction details and feature contribution percentages |
| `segments_csv.csv` | Model error analysis across different price segments |

## 📂 Dataset

The original CSV datasets are not included in this repository.

Download the corresponding CarDekho datasets from Kaggle and place them in the project directory.

Required files:
- `cars_listings.csv`
- `heldout_cars.csv`

**Note:** The outputs included in this repository were generated using the original project datasets. Different dataset versions may produce different results.

## 🚀 Installation & Usage

Install the required dependencies:

```bash
pip install pandas numpy scikit-learn
```

Place the required CSV files in the project directory and run the notebook to reproduce the analysis and predictions.

## ⚠️ Limitations

- The dataset contains historical asking prices rather than verified transaction prices.
- Location, vehicle condition, accident history, service records and colour are not included in the available features.
- Predictions are estimates and should not be treated as guaranteed market valuations.

## 👩‍💻 Project Focus

This project demonstrates practical application of data preprocessing, feature engineering, regression modelling, cross-validation, model evaluation and prediction interpretation in a real-world pricing problem.
