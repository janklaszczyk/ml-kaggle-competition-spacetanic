# Spacetanic Project

## Overview
The **Spacetanic Project** is a machine learning project aimed at predicting which passengers aboard the Spaceship Titanic were transported to another dimension due to a spacetime anomaly. This project is based on the Kaggle competition [Spaceship Titanic](https://www.kaggle.com/competitions/spaceship-titanic).

## Context
In the year 2912, the Spaceship Titanic, an interstellar passenger liner, collided with a spacetime anomaly during its maiden voyage. As a result, nearly half of the passengers were transported to an alternate dimension. Using the data recovered from the ship's damaged computer system, the goal is to predict which passengers were transported.

## Goals
1. **Predict Transported Status**: Determine which passengers were transported to another dimension.
2. **Achieve High Accuracy**: Obtain an accuracy score of **0.79 or higher** in the Kaggle competition.

## Dataset
The dataset consists of the following files:
- **`train.csv`**: Training data with ~8700 passenger records.
- **`test.csv`**: Test data with ~4300 passenger records.

### Features
- **PassengerId**: Unique ID for each passenger.
- **HomePlanet**: The planet the passenger departed from.
- **CryoSleep**: Whether the passenger was in cryosleep during the voyage.
- **Cabin**: Cabin details (deck/num/side).
- **Destination**: The planet the passenger was traveling to.
- **Age**: Age of the passenger.
- **VIP**: Whether the passenger paid for VIP service.
- **RoomService, FoodCourt, ShoppingMall, Spa, VRDeck**: Amounts billed at various amenities.
- **Name**: Passenger's name.
- **Transported**: Target variable indicating if the passenger was transported.

## Methodology
### 1. Exploratory Data Analysis (EDA)
- Analyzed missing values and outliers.
- Visualized distributions of numerical and categorical features.
- Performed feature engineering, such as splitting the `Cabin` column into `Deck`, `Num`, and `Side`.

### 2. Feature Engineering
- Dropped irrelevant features like `PassengerId` and `Name`.
- Transformed categorical features into numerical formats.
- Imputed missing values using median for numerical features and mode for categorical features.

### 3. Machine Learning Models
The following models were evaluated:
- Logistic Regression
- Random Forest
- LightGBM
- XGBoost

### 4. Model Selection and Tuning
- **LightGBM** was selected as the best-performing model based on accuracy and AUC.
- Hyperparameter tuning was performed using **Optuna** to further improve the model's performance.

### 5. Kaggle Submission
- The final model was trained on the entire training dataset.
- Predictions were made on the test dataset and submitted to Kaggle.

## Results
- **Best Model**: LightGBM with tuned hyperparameters.
- **Accuracy**: Achieved a Kaggle leaderboard score of **0.79+**.
- **Key Features**: `Age` and `Num` were identified as the most important features.

## Next Steps
1. Further feature engineering, such as binning `Age` and `Num`.
2. Investigate the reasons behind missing values and the high proportion of young travelers.

## How to Run
1. Install the required Python libraries:
   ```bash
   pip install requirements.txt
2. create a `credentials.py` file with content in the format:
    ```bash
    API_key = {"username":"YOUR_USERNAME","key":"YOUR_KEY"}