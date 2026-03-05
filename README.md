# Titanic Survival Prediction

Machine learning project to predict the survival of passengers aboard the Titanic using the Kaggle Titanic dataset.

## Problem Statement

The objective of this project is to build a machine learning model that predicts whether a passenger survived the Titanic disaster based on passenger information such as age, gender, ticket class, and family relationships.

## Dataset

Source: Kaggle Titanic Competition

The dataset contains passenger attributes including:

- PassengerId
- Pclass (Passenger class)
- Name
- Sex
- Age
- SibSp (Siblings/Spouses aboard)
- Parch (Parents/Children aboard)
- Ticket
- Fare
- Cabin
- Embarked
- Survived (Target variable)

## Project Workflow

### 1. Data Exploration
- Understanding the structure of the dataset
- Identifying missing values
- Analyzing feature distributions
- Studying relationships between features and survival

### 2. Data Preprocessing
- Handling missing values in Age, Cabin, and Embarked
- Encoding categorical variables
- Feature scaling where necessary

### 3. Feature Engineering
Key features created or used:

- Passenger Class
- Sex
- Age
- Fare
- Family Size (SibSp + Parch)
- Embarked Port

### 4. Model Training

The following machine learning models were tested:

- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting

### 5. Model Evaluation

Models were evaluated using validation accuracy and performance comparison across algorithms.

The best performing model was selected to generate predictions for Kaggle submission.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Repository Structure

```
Titanic-Survival-Prediction
│
├── data
│   ├── train.csv
│   └── test.csv
│
├── notebooks
│   └── titanic_analysis.ipynb
│
├── submissions
│   └── submission.csv
│
└── README.md
```

## Results

The final model achieved competitive performance on the Kaggle leaderboard.

## Future Improvements

- Hyperparameter tuning
- Ensemble learning
- Advanced feature engineering
- Deep learning approaches

## Author

Arkadip Som
