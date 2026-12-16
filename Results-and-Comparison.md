## Multiple Linear Regression Results

### The final multiple linear regression model achieved the following results:

Evaluation metric | Value
-- | --
Training MSE | 47.88 MPa²
Testing MSE | 58.55 MPa²
Testing RMSE | 7.65 MPa
Testing R² | 0.804


The testing R² of 0.804 indicates that approximately 80.4% of the variation in concrete compressive strength within the testing dataset was accounted for by the model.

The relatively small difference between training and testing MSE does not suggest severe overfitting. However, the remaining prediction error indicates that the model may not fully capture the relationships between concrete mixture composition, curing age, and compressive strength.

<img width="1198" height="501" alt="residualscompa" src="https://github.com/user-attachments/assets/3b5d4b9c-b6c7-494f-8881-bab9f1edf005" />

To further evaluate the performance of the multiple linear regression model, residual plots were generated for both the training and testing datasets. The two plots exhibit relatively similar residual distributions, supporting the conclusion that the model does not demonstrate severe overfitting.

However, both plots exhibit increasing residual dispersion as predicted compressive strength increases. Residuals are relatively concentrated at predicted strengths below approximately 15 MPa but become considerably more dispersed between 30 and 60 MPa. This suggests the presence of heteroscedasticity, indicating that the variability of prediction errors is not constant across strength ranges.

Additionally, both plots exhibit some clustering of positive and negative residuals at similar predicted strength ranges. These patterns suggest that certain relationships between predictors and compressive strength may remain inadequately represented by the linear regression model. Such limitations provide further motivation for evaluating a more flexible modeling technique, such as random forest regression.

## Random Forest Regression Results

### Hyperparameter Analysis

To examine the effects of individual hyperparameters, we compared selected model configurations while holding the other parameters constant.

When the maximum number of features was fixed at six and the maximum depth was fixed at 20, increasing the number of trees from 300 to 500 reduced the cross-validation MSE from 28.2869 to 28.0027. This suggests that averaging predictions from additional trees improved model performance, although the improvement was relatively small.

When the number of trees was fixed at 500 and the maximum depth was fixed at 20, reducing the number of candidate features from eight to six decreased the cross-validation MSE from 28.5150 to 28.0027. Considering fewer predictors at each split may increase diversity among the trees and reduce their correlation.

Finally, when the number of trees was fixed at 500 and the maximum number of features was fixed at six, removing the maximum depth restriction reduced the cross-validation MSE from 28.0027 to 27.9898. However, this improvement was minimal.

Among these selected comparisons, adjusting the number of candidate predictors produced the largest reduction in cross-validation MSE, followed by increasing the number of trees and removing the depth restriction.

### Final Model Selection

The five configurations with the lowest cross-validation MSE are presented below.

| Number of Trees | Maximum Features | Maximum Depth | CV MSE (MPa²) |
|---:|---:|---:|---:|
| 500 | 6 | None | 27.9898 |
| 500 | 6 | 20 | 28.0027 |
| 300 | 6 | None | 28.2396 |
| 300 | 6 | 20 | 28.2869 |
| 500 | 8 | 20 | 28.5150 |

The final model was selected based on the lowest cross-validation MSE among the 27 configurations tested.

The selected model consisted of 500 decision trees, considered six candidate predictors at each split, and did not impose a maximum tree depth.

Compared with the initial model, hyperparameter tuning reduced the cross-validation MSE from 29.2985 to 27.9898, representing an improvement of approximately 4.47%.

The selected model was then retrained using the complete training set and evaluated on the separate testing set.



##Model Comparison

### The final performance of both models was compared using testing R^2, mean squared error, and root mean squared error:


Evaluation metric | Multiple linear regression | Random forest
-- | -- | --
<img width="2600" height="800" alt="rf_hyperparameter_analysis" src="https://github.com/user-attachments/assets/995ba7a7-9b04-45d7-b329-cb6abdedd464" />

Testing R² | 0.8040 | 0.9109
Testing MSE | 58.55 | 26.58
Testing RMSE | 7.65 MPa | 5.16 MPa

<img width="818" height="315" alt="tesytttt" src="https://github.com/user-attachments/assets/c4a23603-72cf-45fc-a1ea-bf2e8a1db0e4" />


Random forest regression outperformed multiple linear regression across all three evaluation metrics. In particular, random forest reduced testing MSE by approximately 54.6% and increased testing R² from 0.8040 to 0.9109.

One possible explanation for this improvement is the random forest's ability to represent more complex interactions between predictors. For example, multiple linear regression assigns a constant coefficient to water regardless of the amount of cement present. In reality, the relationship between water and compressive strength may depend on cement content. Random forest can accommodate this relationship by learning different prediction patterns for different combinations of these ingredients. It may also be better at capturing nonlinear relationships between variables. For example, some of the features, like blast furnace slag, fly ash, and superplasticizer have a lot zero values, as these ingredients can sometimes be optional. The linear regression model may not be able to as accurately capture these relationships and the difference between having none of an ingredient and having varying amounts of it. 
The superplasticizer feature also has a concentration of observations at zero and between approximately 5 and 15 kg/m³, with relatively few observations at higher concentrations.This distribution suggests that a single linear coefficient may not adequately describe its predictive relationship across all mixture compositions. This is further evidenced by the fact that the random forest model rated superplasticizer as the fourth most important variable for prediction, while linear regression deemed it statistically insignificant towards the prediction. This key difference is a good example of a feature whose relationship with the response variable was better captured by a nonlinear model. 

<img width="1405" height="766" alt="features_final" src="https://github.com/user-attachments/assets/96d10dc9-49f1-4cb1-8db4-f37d0999d2fd" />


The improved predictive performance of the random forest model suggests that its ability to capture nonlinear relationships and interactions between predictors contributed to its overall predictive accuracy. Therefore, when comparing the two models, random forest is preferable if the primary goal is accurately predicting concrete compressive strength. However, both models have their usefulness.

Although the multiple linear regression model was not as effective at predicting strength, it makes it easier to interpret the relationship between each predictor and strength while holding the other predictors constant. In a problem such as this, it may be beneficial to utilize both models depending on the ultimate goals.

For example, suppose a construction company is attempting to develop a concrete mixture that provides sufficient compressive strength while minimizing material costs. If certain ingredients are considerably more expensive than others, the company could utilize linear regression to estimate how reducing the quantity of an expensive ingredient might affect predicted strength. However, if the primary objective were to identify the strongest mixture among several feasible alternatives, the company could compare their predicted strengths using the more accurate random forest model.

By utilizing both models, the company could benefit from the interpretability of multiple linear regression and the predictive accuracy of random forest when identifying promising mixtures for further experimental testing.

