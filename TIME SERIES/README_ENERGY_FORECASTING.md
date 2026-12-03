
# Energy Consumption Forecasting — LSTM vs Linear Regression

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Time Series](https://img.shields.io/badge/Time%20Series-Forecasting-blue)

## Overview

This project explores hourly energy consumption forecasting using a Long Short-Term Memory (LSTM) neural network and a Linear Regression baseline.

The objective is to predict electricity demand from historical observations, calendar information and temporal patterns while comparing traditional Machine Learning and Deep Learning approaches.

The project covers time series preprocessing, feature engineering, neural network development, model training and comparative performance evaluation.

Developed as part of the Master's Degree in Applied Artificial Intelligence at Instituto Europeo de Posgrado (IEP).

## Objectives

- Analyze historical energy consumption patterns.
- Identify periodicity and seasonal behavior.
- Transform time series data into a supervised learning problem.
- Implement temporal feature engineering.
- Develop an LSTM neural network using PyTorch.
- Establish a Linear Regression baseline.
- Compare forecasting performance using regression metrics.
- Analyze the relationship between model complexity and predictive performance.

## Dataset

The project uses the PJME hourly energy consumption dataset.

Dataset file: `PJME_hourly.csv`

The original dataset contains two main variables:

| Variable | Description |
|---|---|
| Datetime | Timestamp of the observation |
| PJME_MW | Estimated electricity demand in megawatts |

The initial exploratory analysis reveals recurring consumption patterns, seasonal behavior and periods of increased electricity demand.

## Technologies

| Technology | Purpose |
|---|---|
| Python | Programming and model development |
| Pandas | Time series manipulation and feature engineering |
| NumPy | Numerical operations |
| PyTorch | LSTM architecture and neural network training |
| Scikit-learn | Data preprocessing, baseline modeling and evaluation |
| Matplotlib | Training and validation loss visualization |
| Plotly | Interactive time series visualization |
| Holidays | US public holiday feature generation |
| Jupyter Notebook | Interactive experimentation |

## Methodology

### 1. Time Series Preprocessing

- Load historical hourly energy consumption data.
- Convert timestamps into datetime format.
- Set the datetime column as the index.
- Sort observations chronologically.
- Visualize consumption patterns.
- Remove missing values generated during lag creation.

### 2. Feature Engineering

The original time series is transformed into a supervised regression problem using time-delay embedding.

The model uses:

- 100 historical lag features.
- A one-step-ahead forecasting horizon.
- Hour of the day.
- Day of the month.
- Month of the year.
- Day of the week.
- US public holiday indicators.

These features provide historical and calendar information for electricity demand forecasting.

### 3. Dataset Splitting

The LSTM dataset is divided chronologically:

| Dataset | Proportion |
|---|---:|
| Training | 60% |
| Validation | 20% |
| Test | 20% |

Random shuffling is disabled to preserve temporal relationships.

MinMaxScaler is used to normalize the input features and target values.

The processed data is converted into PyTorch tensors and organized using TensorDataset and DataLoader.

### 4. LSTM Architecture

A custom LSTM model is implemented using PyTorch's `nn.Module`.

The architecture includes stacked LSTM layers, dropout regularization and a fully connected output layer.

| Hyperparameter | Value |
|---|---:|
| Input features | 105 |
| Hidden dimension | 64 |
| LSTM layers | 3 |
| Output dimension | 1 |
| Dropout | 0.2 |
| Batch size | 64 |
| Training epochs | 20 |
| Learning rate | 0.001 |
| Weight decay | 0.000001 |
| Optimizer | Adam |
| Loss function | MSE |

The original implementation represents historical observations as lag features within a single recurrent time step. A sequence-based input representation is proposed as a future improvement.

### 5. Model Training

A custom Optimization class manages:

- Forward propagation.
- Loss calculation.
- Backpropagation.
- Parameter optimization.
- Validation loss calculation.
- Model weight persistence.
- Training and validation loss visualization.
- Test set predictions.

Validation and test predictions are performed without gradient updates.

### 6. Baseline Model

A Linear Regression model is implemented using Scikit-learn as a reference for evaluating the LSTM architecture.

The baseline uses the same engineered features but follows an 80% training and 20% test split.

This difference in training data availability must be considered when interpreting the comparison.

## Forecasting Workflow

```mermaid
flowchart TD
    A[Hourly Energy Consumption] --> B[Time Series Preprocessing]
    B --> C[Exploratory Data Analysis]
    C --> D[Feature Engineering]
    D --> E[Lag and Calendar Features]
    E --> F[Chronological Data Splitting]
    F --> G[Data Normalization]
    G --> H[PyTorch LSTM]
    F --> I[Linear Regression Baseline]
    H --> J[Model Predictions]
    I --> K[Baseline Predictions]
    J --> L[Performance Evaluation]
    K --> L
    L --> M[Model Comparison]
```

## Results

The following results were recorded during the final comparative experiment in the original notebook:

| Metric | LSTM | Linear Regression |
|---|---:|---:|
| MAE (MW) | 870.74 | 202.35 |
| RMSE (MW) | 1046.94 | 280.74 |
| R² Score | 0.9740 | 0.9981 |

The LSTM model achieved an R² score of approximately 0.974, explaining around 97.4% of the variance in the test observations.

However, Linear Regression achieved lower prediction errors and a higher R² score in the recorded experiment.

The training and validation loss curves also show a progressive reduction in prediction loss throughout the LSTM training process.

## Model Comparison and Conclusions

The results highlight the importance of establishing baseline models before adopting more complex Deep Learning architectures.

Although LSTM networks are commonly used for time series forecasting, the Linear Regression baseline achieved better recorded performance in this particular experiment.

The strong relationship between historical lag features and short-term electricity demand may contribute to the effectiveness of the simpler model.

However, the comparison is not fully controlled because both models use different training proportions. The LSTM input representation also limits its ability to exploit recurrent temporal relationships.

Further experimentation is required before drawing definitive conclusions about the relative performance of both architectures.

## How to Run

### 1. Install Dependencies

```bash
pip install pandas numpy matplotlib plotly holidays scikit-learn torch jupyter
```

### 2. Prepare the Dataset

Obtain the PJME hourly energy consumption dataset.

Place the following file in the notebook's working directory:

`PJME_hourly.csv`

The dataset is not included in the repository.

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 4. Open the Project

[Practica_3_Time_Series.ipynb](./Practica_3_Time_Series.ipynb)

Execute the notebook cells sequentially to preprocess the data, train the models and compare their predictions.

## Key Skills Demonstrated

- Time series analysis and forecasting.
- Exploratory Data Analysis (EDA).
- Temporal feature engineering.
- Time-delay embedding.
- Chronological dataset splitting.
- Data normalization.
- PyTorch neural network development.
- LSTM architectures.
- Custom training and validation loops.
- Baseline model development.
- Comparative model evaluation.
- Interactive data visualization.

## Limitations and Future Improvements

- Use identical training and test partitions for both models.
- Restructure LSTM inputs into genuine temporal sequences.
- Implement separate feature and target scalers.
- Introduce persistence and seasonal naive baselines.
- Apply walk-forward validation.
- Optimize LSTM hyperparameters.
- Implement early stopping.
- Introduce additional forecasting horizons.
- Explore GRU and Transformer-based architectures.
- Set random seeds to improve reproducibility.
- Improve model checkpoint naming and storage.
- Optimize lag feature generation.
- Develop an interactive forecasting dashboard.

## Project Status

Completed academic project developed for educational and portfolio purposes.
