# Store_Item_Demand_Forecasting.ipynb
# Store Item Demand Forecasting

## Project Overview

This project explores historical store sales data and uses Python and machine learning to analyse sales patterns and forecast product demand.

The goal is to understand product performance, store-wise sales, seasonal trends, and the factors that may help predict future sales.

## Dataset

**Source:** [Store Item Demand Forecasting Challenge – Kaggle](https://www.kaggle.com/competitions/demand-forecasting-kernels-only/data)

The dataset contains historical daily sales for multiple stores and products.

The original dataset files are not included in this repository. Download them from Kaggle to run the notebook.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Google Colab

## Project Workflow

1. Data loading and inspection
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Best-selling product analysis
5. Store-wise sales analysis
6. Monthly and yearly sales trends
7. Day-of-week sales analysis
8. Outlier analysis
9. Feature engineering
10. Random Forest model training
11. Model evaluation using MAE and RMSE
12. Feature importance analysis

## Machine Learning Model

**Model:** Random Forest Regressor

**Evaluation metrics:**

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

## Results

The model was evaluated using a time-based training and validation split.

Add the actual MAE and RMSE values from the notebook here. Also include a short explanation of the feature-importance results.

**Validation limitation:** The current lag-feature validation setup uses actual sales from earlier dates in the validation period. This can make the validation results more optimistic than a true multi-step future forecast. A leakage-safe forecasting evaluation is a future improvement.

## How to Run

1. Clone or download this repository.
2. Download the dataset from Kaggle.
3. Upload `train.csv`, `test.csv`, and `sample_submission.csv` to your Colab environment.
4. Open `Store_Item_Demand_Forecasting.ipynb` in Google Colab.
5. Run the notebook cells in order.

## Future Improvements

- Improve validation to simulate genuine future forecasting.
- Compare Random Forest with other regression models.
- Generate predictions for the Kaggle test dataset.
- Tune model hyperparameters.
- Improve forecasting accuracy.

##

