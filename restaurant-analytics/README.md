# Restaurant Analytics
# Fine Dining Reservation Cancellation Modeling

This project predicts daily reservation cancellations at a fine dining restaurant, using day of week as the predictor. I compared three models built in R: Poisson regression, random forest and gradient boosting (GBM).

## Data
76 days of reservation data, split in date order: the first 53 days for training and the last 23 for testing. The data is private and not included.

## Poisson Regression
![Poisson: actual vs predicted](images/Poisson%20Restaurant%20Model.png)

## Random Forest
![Random forest: actual vs predicted](images/Random%20Forest%20Model.png)

## Gradient Boosting
![GBM: actual vs predicted](images/GBM%20Poisson%20Model.png)

![GBM: selecting the number of trees](images/GBM%20Restaurant%20Model.png)

## Results
| Model | RMSE | R² | MAE |
|---|---|---|---|
| Poisson Regression | 10.056 | 0.036 | 7.536 |
| Random Forest | 10.027 | 0.042 | 7.544 |
| GBM (Poisson) | 10.565 | -0.064 | 8.428 |

## Takeaways
Day of week alone did not reliably predict cancellations. Next, I would add party size, booking lead time, weather and holidays.
