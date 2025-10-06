
# Rainfall Prediction using Machine Learning

Rainfall Prediction is the application of meteorology and machine learning to predict the amount of rainfall over a region. It is important to exactly determine the rainfall for effective use of water resources, crop productivity and pre-planning of water structures.

Moreover, rainfall greatly affects human life in various sectors such as agriculture and transportation. Additionaly, it can cause natural disasters such as drought, floods, and landslides. The aim of this project is to build an accurate rainfall prediction model so that prescriptive measures can be made.



The main objective of this project is to identify the relevant atmospheric features that cause rainfall and predict the intensity
of daily rainfall using various machine learning algorithms such as Multivariate Linear Regression (MLR), Multilayer Perceptron Regressor (Neural Network), KNeighbors Regressor, Ridge Regression, Random Forest Regressor, and Support Vector Regression (SVR).


The dataset was collected from Kaggle. It contains meteorological data of Austin, Texas. Further, Austin has a humid subtropical climate, which means it has long, hot summers and typically mild winters.
Therefore, atmospheric features such as temperature, relative humidity, sea level pressure, and wind speed are seen as important features that predict rainfall accurately.






Linear regression is a basic predictive analytics technique that uses historical data to predict an output variable. It is popular for predictive modelling because it is easily understood and can be explained using plain English.


Understanding how to implement linear regression models can unearth stories in data to solve important problems.







#### RandomForestRegressor
```http
  from sklearn.ensemble import RandomForestRegressor
```


n_estimators: int, default=100
The number of trees in the forest.

criterion: {“squared_error”, “absolute_error”, “friedman_mse”, “poisson”}, default=”squared_error”
The function to measure the quality of a split. Supported criteria are “squared_error” for the mean squared error, which is equal to variance reduction as feature selection criterion and minimizes the L2 loss using the mean of each terminal node, “friedman_mse”, which uses mean squared error with Friedman’s improvement score for potential splits, “absolute_error” for the mean absolute error, which minimizes the L1 loss using the median of each terminal node, and “poisson” which uses reduction in Poisson deviance to find splits. Training using “absolute_error” is significantly slower than when using “squared_error”.

N
max_depth: int, default=None
The maximum depth of the tree. If None, then nodes are expanded until all leaves are pure or until all leaves contain less than min_samples_split samples.

min_samples_split: int or float, default=2
The minimum number of samples required to split an internal node:


Install my-project with npm

```bash
  npm install my-project
  cd my-project
```
    
## Deployment

To deploy this project run

```bash
  npm run deploy
```
<img width="621" height="610" alt="output" src="https://github.com/user-attachments/assets/192364aa-de15-4463-9b8b-8754b9360dbb" />
<img width="621" height="610" alt="output" src="https://github.com/user-attachments/assets/7d183564-c484-40e6-9ced-e531601da4a2" />
<img width="720" height="720" alt="Rainfall Predictions" src="https://github.com/user-attachments/assets/7be6c7f0-19d9-42a9-bb8d-ff9518c0d3f7" />
<img width="427" height="251" alt="image" src="https://github.com/user-attachments/assets/768e4f4a-6aa4-4f2a-bea5-8cab7d8c9349" />
<img width="1299" height="737" alt="Rainfall_Prediction_BI_report" src="https://github.com/user-attachments/assets/54a5feb2-77b0-4cb8-aae7-b1d8c68fa7c0" />






