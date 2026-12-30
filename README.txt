# 🌾 Pest Risk Prediction System

A Machine Learning-based project that predicts agricultural pest risk levels using environmental conditions, soil properties, crop information, and geographical regions in the Tumkur district of Karnataka, India.

The system classifies pest risk into three categories:

- 🟢 **Low Risk**
- 🟠 **Medium Risk**
- 🔴 **High Risk**

This project explores how machine learning can be applied to agricultural risk assessment using environmental and crop-related features.

## 📌 Project Overview

Pest outbreaks can be influenced by several factors, including temperature, humidity, rainfall, soil conditions, crop type, and crop growth stage.

This project builds a classification system that takes these inputs and predicts a pest risk category.

The project includes:
- Synthetic agricultural dataset generation.
- Exploratory Data Analysis (EDA).
- Data preprocessing and categorical encoding.
- Training multiple classification algorithms.
- Model comparison and evaluation.
- Hyperparameter tuning using GridSearchCV.
- Feature importance analysis.
- Interactive risk prediction through user inputs.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Preprocessing, training and evaluation |
| XGBoost | Gradient boosting classification |

## 📊 Dataset Information

The project uses a **synthetically generated dataset containing 2,000 records and 11 columns**.

The dataset represents agricultural conditions across nine regions of Tumkur district.

### Input Features

| Feature | Description |
|---|---|
| region | Agricultural region |
| temperature | Temperature in °C |
| humidity | Relative humidity (%) |
| rainfall | Rainfall in mm |
| soil_moisture | Soil moisture (%) |
| soil_ph | Soil pH value |
| crop_type | Type of crop |
| crop_stage | Current crop growth stage |
| soil_type | Type of soil |

### Target Variable

`pest_risk`

Three possible classes:
- High
- Medium
- Low

### Dataset Categories

**Regions:** Tumkur, Gubbi, Tiptur, Madhugiri, Sira, Koratagere, Pavagada, Kunigal and Turuvekere.

**Crops:** Ragi, Maize, Tomato, Groundnut, Paddy and Sugarcane.

**Crop Stages:** Seedling, Vegetative, Flowering and Maturity.

**Soil Types:** Red soil, Black soil, Clay and Sandy.

> **Dataset disclaimer:** The dataset is generated using Python with randomized environmental values, region-based adjustments, crop-stage sensitivity factors and a predefined risk-scoring formula. It is intended for learning and experimentation, not as a substitute for real agricultural observations.

## 🔍 Exploratory Data Analysis

Exploratory Data Analysis was performed to understand the dataset and identify patterns.

The analysis includes:

- Distribution of temperature, humidity and rainfall.
- Soil moisture and soil pH distributions.
- Risk score distribution.
- Pest risk distribution.
- Categorical feature analysis.
- Correlation heatmap.

## ⚙️ Machine Learning Workflow

The project follows these steps:

1. **Dataset Generation:** Generate 2,000 synthetic agricultural records.
2. **Data Exploration:** Examine feature distributions and relationships.
3. **Categorical Encoding:** Apply One-Hot Encoding to categorical input features and Label Encoding to the target.
4. **Feature Selection:** Separate input features and target variable. The generated `risk_score` is excluded from model inputs.
5. **Train-Test Split:** Split the dataset into 80% training data and 20% testing data.
6. **Feature Scaling:** Apply StandardScaler to the training and testing features.
7. **Model Training:** Train Random Forest, Logistic Regression and XGBoost classifiers.
8. **Model Evaluation:** Compare accuracy, precision, recall and F1-score.
9. **Cross-Validation:** Evaluate models using 5-fold cross-validation.
10. **Hyperparameter Tuning:** Optimize XGBoost using GridSearchCV.
11. **Prediction:** Accept agricultural inputs and predict the pest risk category.

## 🤖 Models Implemented

Three classification algorithms were implemented and compared.

- Random Forest Classifier
- Logistic Regression
- XGBoost Classifier

### Model Performance Comparison

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Random Forest | 80.75% | 81.73% | 80.75% | 79.94% |
| Logistic Regression | 83.25% | 83.20% | 83.25% | 83.13% |
| XGBoost | 83.25% | 83.13% | 83.25% | 83.07% |
| **Tuned XGBoost** | **84.00%** | **84.00%** | **84.00%** | **84.00%** |

*Metrics are based on the supplied test-set evaluation outputs. Values are rounded.*

### Tuned XGBoost

GridSearchCV was used to find better XGBoost hyperparameters.

**Best parameters:**

```python
{
    'colsample_bytree': 0.8,
    'learning_rate': 0.1,
    'max_depth': 3,
    'n_estimators': 200,
    'subsample': 1.0
}
```

**Best cross-validation accuracy:** 80.5%

**Test accuracy after tuning:** 84%

### Classification Performance

Tuned XGBoost classification report:

| Class | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| High | 0.70 | 0.41 | 0.52 |
| Medium | 0.80 | 0.82 | 0.81 |
| Low | 0.88 | 0.89 | 0.88 |

The model performs better on Low and Medium risk categories than on High risk. The relatively low recall for High risk indicates that some high-risk samples are incorrectly classified.

## 📈 Visualizations

The project includes visualizations for:

- Environmental and soil feature distributions.
- Pest risk category distribution.
- Model performance comparison.
- Tuned XGBoost feature importance.

Feature importance analysis helps identify which input variables contribute most to the trained XGBoost model's predictions.

## 🚀 Interactive Prediction

An interactive prediction function allows users to enter:

- Region
- Temperature
- Humidity
- Rainfall
- Soil moisture
- Soil pH
- Crop type
- Crop stage
- Soil type

The input is preprocessed using the same encoding and scaling workflow before being passed to the trained model.

The system then returns the predicted pest risk category.

## ▶️ How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

### 2. Navigate to the project folder

```bash
cd YOUR_REPOSITORY
```

### 3. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
```

### 4. Run the notebook

Open the Jupyter Notebook in Google Colab or Jupyter Notebook and execute the cells in order.

## 🔮 Future Improvements

- Collect real-world agricultural and pest occurrence data.
- Improve detection of the High Risk category.
- Integrate real-time weather information.
- Incorporate actual soil sensor measurements.
- Build a web-based prediction interface.
- Deploy the trained model as an API.
- Validate predictions with agricultural experts and field observations.

## ⚠️ Limitations

- The current dataset is synthetic and does not represent verified field observations.
- Model performance on synthetic data does not establish real-world predictive accuracy.
- High-risk classification recall is relatively low.
- Feature importance reflects patterns in the generated dataset, not necessarily real-world pest biology.
- The predictions should not be used to make pesticide application decisions.

## 👨‍💻 Author

**Manoj G**

Machine Learning Project

---

⭐ If you find this project interesting, feel free to explore the code and suggest improvements.
