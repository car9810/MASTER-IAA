
# Explainable Machine Learning — Housing Price Prediction

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![XAI](https://img.shields.io/badge/Explainable%20AI-LIME-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## Overview

This project explores housing price prediction using a Random Forest regression model combined with Explainable Artificial Intelligence (XAI) techniques.

The main objective is to develop a predictive model while understanding how individual features influence its predictions, addressing both global and local model interpretability.

Developed as part of the Master's Degree in Applied Artificial Intelligence at Instituto Europeo de Posgrado (IEP).

## Objectives

- Perform exploratory data analysis on a real-world dataset.
- Identify relationships between housing characteristics and property values.
- Train and evaluate a Random Forest regression model.
- Analyze global feature importance.
- Explain individual predictions using LIME.
- Explore the relationship between predictive performance and model interpretability.

## Dataset

The project uses the Boston Housing dataset, which contains structural, environmental, socioeconomic and urban characteristics.

The target variable is `MEDV`, representing the median value of owner-occupied homes in thousands of US dollars.

The dataset is used exclusively for educational purposes. Its historical and ethical limitations make it unsuitable for real-world housing valuation decisions without further review.

## Technologies

| Technology | Purpose |
|---|---|
| Python | Programming and model development |
| Pandas | Data manipulation and exploration |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Model training and evaluation |
| LIME | Local model interpretability |
| Jupyter Notebook | Interactive experimentation |

## Methodology

### 1. Exploratory Data Analysis

- Missing value detection.
- Data type identification.
- Descriptive statistics.
- Univariate and multivariate analysis.
- Distribution and outlier visualization.
- Correlation analysis.
- Analysis of relationships between predictors and the target variable.

### 2. Model Development

A Random Forest Regressor was trained to predict housing prices.

The dataset was divided into:

- Training set: 80%.
- Test set: 20%.
- Random state: 42.

Model performance was evaluated using regression metrics and residual analysis.

### 3. Global Interpretability

The built-in Random Forest feature importance method was used to identify the variables with the greatest influence on the model.

The most relevant features were:

| Feature | Description | Importance |
|---|---|---:|
| RM | Average number of rooms per dwelling | 50.38% |
| LSTAT | Historical socioeconomic indicator | 30.95% |
| DIS | Weighted distance to employment centers | 6.05% |
| CRIM | Per capita crime rate | 3.81% |

These results provide insight into the model's overall behavior. Feature importance does not establish causal relationships.

### 4. Local Interpretability

LIME (Local Interpretable Model-agnostic Explanations) was applied to individual test observations.

This technique provides local explanations of the model's predictions by identifying:

- Features that increase the predicted value.
- Features that decrease the predicted value.
- The relative contribution of each feature.

The local explanations highlight the relevance of variables such as RM and LSTAT, complementing the global feature importance analysis.

## Machine Learning Workflow

```mermaid
flowchart TD
    A[Boston Housing Dataset] --> B[Exploratory Data Analysis]
    B --> C[Feature and Target Separation]
    C --> D[Train-Test Split]
    D --> E[Random Forest Regressor]
    E --> F[Model Predictions]
    F --> G[Performance Evaluation]
    E --> H[Global Feature Importance]
    F --> I[Local Explanations with LIME]
    G --> J[Results and Conclusions]
    H --> J
    I --> J
```

## Results

The following results were recorded in the original notebook:

| Metric | Value |
|---|---:|
| Mean Absolute Error (MAE) | 2.0395 |
| Mean Squared Error (MSE) | 7.9015 |
| Root Mean Squared Error (RMSE) | 2.8110 |
| R² Score | 0.8923 |

The model explains approximately 89.2% of the variance in housing prices on the held-out test set.

Residual analysis shows that prediction errors are generally distributed around zero, although some observations exhibit larger errors.

The interpretability analysis provides additional insight into the features driving the model's predictions.

## How to Run

### 1. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn lime shap jupyter
```

### 2. Prepare the Dataset

Obtain the Boston Housing dataset as a CSV file.

Update the dataset path in the notebook to match its location in your local environment.

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the following notebook:

[Practica 3 Machine Learning.ipynb](./Practica%203%20Machine%20Learning.ipynb)

Review the original package installation cells before execution, as they contain environment-specific dependency instructions.

Run the remaining cells sequentially.

## Key Skills Demonstrated

- Exploratory Data Analysis (EDA).
- Supervised Machine Learning.
- Ensemble regression models.
- Model performance evaluation.
- Residual analysis.
- Feature importance analysis.
- Explainable Artificial Intelligence (XAI).
- Local model interpretability.

## Limitations and Future Improvements

- Implement cross-validation for more robust performance evaluation.
- Optimize Random Forest hyperparameters.
- Compare performance against alternative regression models.
- Extend model interpretability using SHAP.
- Analyze potential bias and fairness issues.
- Replace the historical dataset with a more recent housing dataset.
- Improve dependency management and reproducibility.
- Convert absolute dataset paths into relative paths.

## Project Status

Completed academic project developed for educational and portfolio purposes.
