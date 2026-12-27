# AQI Prediction

A machine learning study that predicts the Air Quality Index from six pollutants: PM2.5, PM10, O₃, NO₂, SO₂ and CO. Related publication: *Air Quality Forecasting Using AI/ML*, IJARESM, March 2025.

## Approach

- **Regression:** linear regression, XGBoost, a 1D CNN, and a hybrid that combines XGBoost and CNN predictions with linear regression
- **Classification:** logistic regression and a linear SVM, predicting whether AQI is above or below the median
- **Time series:** ARIMA and Holt's linear exponential smoothing

The dataset has 1,026 rows. Models use an 80/20 train-test split.

## Results

Figures are from the saved output of `OJT.ipynb`. RMSE is the square root of the reported MSE.

| Regression model | MSE | RMSE |
| --- | --- | --- |
| Linear regression | 637.73 | 25.25 |
| 1D CNN | 308.09 | 17.55 |
| Hybrid (XGBoost + CNN) | 258.26 | 16.07 |
| XGBoost | 258.13 | 16.07 |

The hybrid's predictions were within 10 AQI units of the true value for 97.07% of test rows. It performed about the same as XGBoost alone.

| Above/below-median classifier | Accuracy |
| --- | --- |
| Logistic regression | 97% |
| Linear SVM | 96% |

## Limitations

- A single train-test split, with no cross-validation
- The classifiers separate two classes, not the full Good-to-Severe scale
- The dataset is not in this repository, so the notebook needs your own copy

## Run it

Open `OJT.ipynb` in Google Colab, then change the `read_csv` path to your dataset. It needs the columns `City`, `AQI`, `PM2.5`, `PM10`, `O3`, `NO2`, `SO2` and `CO`.

## Stack

Python, pandas, scikit-learn, XGBoost, TensorFlow/Keras, statsmodels, Matplotlib, Seaborn
