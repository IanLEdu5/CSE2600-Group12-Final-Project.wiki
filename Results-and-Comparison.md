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

## Random Forest Results

### Hyperparameter Analysis

To investigate the effects of individual hyperparameters, we calculated the average cross-validation MSE for each parameter value across all combinations of the other two parameters.

Increasing the number of trees from 100 to 500 reduced the average CV MSE from approximately 29.49 to 29.03. Although additional trees improved prediction performance, the improvement became smaller as the number of trees increased.

The number of candidate predictors had the largest effect on average CV MSE within the tested parameter ranges. Increasing max_features from 3 to 6 reduced the average CV MSE from approximately 30.18 to 28.60, while increasing it further to 8 raised the error to approximately 28.94. Considering too few predictors may limit the quality of individual splits, while considering all predictors may reduce diversity among the trees.

Increasing the maximum depth from 10 to 20 reduced the average CV MSE from approximately 29.95 to 28.88. However, removing the depth restriction produced almost no further improvement.

Overall, adjusting the number of candidate predictors produced the largest improvement in average CV MSE, followed by increasing the maximum tree depth and the number of trees.

<img width="2600" height="800" alt="rf_hyperparameter_analysis" src="https://github.com/user-attachments/assets/338d73a7-2eef-414b-8b7c-f5bc8ccc62a2" />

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

Although the model without a depth restriction achieved the lowest CV MSE, its performance was very close to that of the model with a maximum depth of 20. This suggests that limiting tree depth to 20 could also be a reasonable choice.

The selected model was then retrained using the complete training set and evaluated on the separate testing set.


### Final Model Performance

The final random forest regression model achieved the following results:

| Evaluation Metric | Value |
|---|---:|
| Cross-Validation MSE | 27.99 MPa² |
| Testing MSE | 26.58 MPa² |
| Testing RMSE | 5.16 MPa |
| Testing MAE | 3.48 MPa |
| Testing R² | 0.9109 |

The testing R² of 0.9109 indicates that approximately 91.09% of the variation in concrete compressive strength within the testing dataset was accounted for by the model.

The testing MAE of 3.48 MPa indicates that the predicted compressive strength differed from the actual strength by an average absolute error of 3.48 MPa.

The relatively close cross-validation and testing MSE values suggest that the model achieved reasonably consistent predictive performance on validation and testing data.


### Actual vs. Predicted Strength

The scatter plot below compares the predicted compressive strength with the actual compressive strength of the 201 testing observations. The red dashed diagonal line represents perfect predictions, where the actual and predicted values are equal.

Most observations are located close to the diagonal line, indicating that the random forest model can accurately predict compressive strength for many concrete mixtures.

However, several observations with higher actual compressive strength fall noticeably below the diagonal line, indicating underestimation. For example, one observation with an actual strength of approximately 82 MPa was predicted to have a strength of approximately 49 MPa.

Although the overall prediction performance was strong, these observations demonstrate that the model may still have difficulty predicting some high-strength concrete mixtures.

<img width="1180" height="977" alt="rf_actual_vs_predicted" src="https://github.com/user-attachments/assets/e27b098c-005c-4aaa-9313-9332a5180c71" />

### Feature Importance

Feature importance was examined to identify which predictors contributed most to the reduction of prediction error within the random forest trees.

Curing age was the most important predictor, with an importance score of approximately 0.35, followed by cement at approximately 0.30. Together, these two predictors accounted for approximately 65% of the total feature importance.

Water was the third most important predictor, followed by superplasticizer. Notably, superplasticizer was retained by the random forest model and ranked fourth in feature importance, whereas it was removed from the final multiple linear regression model.

This difference suggests that superplasticizer may contain useful predictive information that is not fully represented by the linear regression specification, potentially through nonlinear relationships or interactions with other predictors.

However, feature importance represents a predictor's contribution within the fitted model and should not be interpreted as a direct causal effect on concrete compressive strength.

<img width="1579" height="977" alt="rf_feature_importance" src="https://github.com/user-attachments/assets/e1d650fa-a465-4c0d-9738-9e16bc65daa5" />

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
<img width="2600" height="800" alt="rf_hyperparameter_analysis" src="https://github.com/user-attachments/assets/f56f436e-6651-4bc1-86a6-b184e9f7ad7f" />




## Model Comparison

### The final performance of both models was compared using testing R^2, mean squared error, and root mean squared error:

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

