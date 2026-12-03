
# Movie Recommendation System — Matrix Factorization and Hyperparameter Optimization

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Surprise](https://img.shields.io/badge/Surprise-Recommender%20Systems-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Collaborative%20Filtering-orange)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

## Overview

This project explores collaborative filtering and matrix factorization techniques for movie recommendation systems using the MovieLens 100K dataset.

The main objective is to predict user ratings by learning latent representations of users and movies, while comparing different hyperparameter optimization strategies.

The project combines library-based recommendation algorithms with a custom implementation of matrix factorization using Stochastic Gradient Descent (SGD).

Developed as part of the Master's Degree in Applied Artificial Intelligence at Instituto Europeo de Posgrado (IEP).

## Objectives

- Develop a collaborative filtering recommendation model.
- Implement matrix factorization using the Surprise library.
- Apply regularization to reduce overfitting.
- Optimize model hyperparameters using Grid Search and Random Search.
- Implement matrix factorization from scratch using NumPy.
- Compare predictive performance using RMSE.
- Analyze the impact of hyperparameter optimization.

## Dataset

The project uses the MovieLens 100K dataset provided by GroupLens Research.

[Official MovieLens Dataset](https://grouplens.org/datasets/movielens/100k/)

| Characteristic | Value |
|---|---:|
| Ratings | 100,000 |
| Users | 943 |
| Movies | 1,682 |
| Rating scale | 1–5 |

The dataset contains the following variables:

- User ID.
- Movie ID.
- Rating.
- Timestamp.

The ratings are loaded using the Surprise Reader class and divided into training and test sets.

## Technologies

| Technology | Purpose |
|---|---|
| Python | Programming and algorithm development |
| NumPy | Matrix operations and numerical computation |
| Surprise | Collaborative filtering and recommendation algorithms |
| Matplotlib | Model performance visualization |
| Google Colab | Interactive experimentation |
| MovieLens | Movie rating dataset |

## Methodology

### 1. Data Preparation

- Download the MovieLens 100K dataset.
- Extract the original rating files.
- Configure the Surprise Reader.
- Load user-item interactions.
- Split the dataset into training and test sets.

| Parameter | Value |
|---|---|
| Training set | 80% |
| Test set | 20% |
| Random state | 42 |

### 2. Baseline SVD Model

The initial recommendation model uses the SVD algorithm provided by the Surprise library.

This algorithm learns latent representations of users and items to estimate unknown ratings.

| Hyperparameter | Value |
|---|---:|
| Latent factors | 100 |
| Training epochs | 20 |
| Learning rate | 0.005 |
| Regularization | 0.02 |

The baseline model provides a reference for evaluating subsequent optimization strategies.

### 3. Grid Search Optimization

Grid Search is applied to evaluate predefined combinations of hyperparameters.

| Hyperparameter | Candidate values |
|---|---|
| Latent factors | 50, 100 |
| Training epochs | 20, 30 |
| Learning rate | 0.005, 0.01 |
| Regularization | 0.02, 0.05 |

The search evaluates 16 hyperparameter combinations using three-fold cross-validation and selects the configuration with the lowest average RMSE.

### 4. Random Search Optimization

A custom Random Search procedure evaluates randomly selected hyperparameter configurations.

| Hyperparameter | Candidate values |
|---|---|
| Latent factors | 50, 75, 100, 125 |
| Training epochs | 20, 25, 30 |
| Learning rate | 0.002, 0.005, 0.01 |
| Regularization | 0.02, 0.05, 0.1 |

The procedure includes:

- 10 randomly sampled configurations.
- Three-fold cross-validation.
- Average RMSE calculation.
- Selection of the best-performing configuration.
- Retraining using the selected hyperparameters.

### 5. Matrix Factorization from Scratch

A custom matrix factorization algorithm is implemented using NumPy and Stochastic Gradient Descent.

Users and movies are represented by two latent factor matrices:

- P: user latent factor matrix.
- Q: item latent factor matrix.

Predicted ratings are calculated using the dot product of the corresponding latent vectors.

During training, prediction errors are calculated and both matrices are updated iteratively using SGD and regularization.

| Hyperparameter | Value |
|---|---:|
| Latent factors | 20 |
| Training epochs | 20 |
| Learning rate | 0.005 |
| Regularization | 0.02 |
| Random seed | 42 |

Predictions are clipped to the original rating scale of 1 to 5 during evaluation.

Unknown users and items are excluded from the custom model evaluation.

## Recommendation Workflow

```mermaid
flowchart TD
    A[MovieLens 100K Dataset] --> B[Data Preparation]
    B --> C[Train-Test Split]
    C --> D[Baseline SVD]
    B --> E[Grid Search]
    B --> F[Random Search]
    C --> G[Custom Matrix Factorization]
    E --> H[Optimized SVD]
    F --> I[Optimized SVD]
    D --> J[RMSE Evaluation]
    H --> J
    I --> J
    G --> J
    J --> K[Model Comparison]
```

## Results

The following results are documented in the original project:

| Model | RMSE |
|---|---:|
| Baseline SVD | 0.9352 |
| SVD + Grid Search | 0.9213 |
| SVD + Random Search | 0.9145 |
| Custom Matrix Factorization with SGD | 0.9395 |

Random Search achieved the lowest recorded RMSE among the evaluated configurations.

Compared with the baseline SVD model, the optimized model reduced RMSE by approximately 2.21%.

The custom SGD implementation achieved results close to the baseline SVD model, demonstrating the underlying principles of matrix factorization without relying on a pre-built recommendation algorithm.

## Conclusions

The recorded results illustrate how hyperparameter optimization can improve rating prediction performance.

Random Search achieved better results than Grid Search within the configurations explored in this experiment.

The custom matrix factorization implementation provides additional insight into latent representations, gradient-based optimization and regularization.

However, hyperparameter selection was performed using the complete dataset, including observations reserved for the final test set. Therefore, the reported results should be considered exploratory rather than independent estimates of generalization performance.

## How to Run

### 1. Install Dependencies

```bash
pip install numpy pandas matplotlib scikit-surprise
```

### 2. Download the Dataset

Download the MovieLens 100K dataset from GroupLens:

https://files.grouplens.org/datasets/movielens/ml-100k.zip

Extract the dataset into the project's working directory.

The expected dataset path is:

`ml-100k/u.data`

### 3. Open the Project

[practica_2_rs.py](./practica_2_rs.py)

The original file was exported from Google Colab and contains notebook-specific shell commands.

To execute the project:

- Import the code into Google Colab or Jupyter Notebook and execute it in cells.
- Alternatively, remove the notebook-specific shell commands before running it as a standard Python script.

After adapting the file for local execution, run:

```bash
python practica_2_rs.py
```

## Key Skills Demonstrated

- Recommendation systems.
- Collaborative filtering.
- Latent factor models.
- Matrix factorization.
- Hyperparameter optimization.
- Grid Search and Random Search.
- Cross-validation.
- Stochastic Gradient Descent.
- Regularization.
- Algorithm implementation from scratch.
- Model evaluation and comparison.
- Numerical computation with NumPy.

## Limitations and Future Improvements

- Restrict hyperparameter optimization to the training dataset.
- Preserve an independent test set.
- Evaluate all models using identical test observations.
- Implement user and item bias terms in the custom SGD model.
- Introduce additional recommendation algorithms.
- Implement Top-N movie recommendations.
- Evaluate ranking metrics such as Precision@K, Recall@K and NDCG.
- Address the cold-start problem.
- Compare computational efficiency across optimization strategies.
- Develop an interactive recommendation interface using Streamlit.
- Save and export trained models.
- Improve dependency management and reproducibility.

## Project Status

Completed academic project focused on rating prediction, collaborative filtering and recommendation algorithm optimization.
