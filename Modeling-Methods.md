### Multiple Linear Regression

## Model Selection_

Multiple linear regression was selected as a baseline model for predicting concrete compressive strength because the response variable is continuous and several mixture components may contribute to its value. Additionally, linear regression allows us to interpret the direction and magnitude of the relationship between individual predictors and compressive strength while controlling for the other predictors.
The model was fitted using Ordinary Least Squares (OLS) through the Python statsmodels library. OLS estimates regression coefficients by minimizing the sum of squared differences between observed and predicted compressive strength.
Following the removal of duplicate observations, the dataset was randomly divided into an 80% training set and a 20% testing set using a random seed of 42.

## Feature Preprocessing_

Logarithmic Transformation of Age

The initial linear regression model assumed that each additional day of curing was associated with a constant increase in compressive strength. However, concrete generally develops strength more rapidly during earlier curing periods, with smaller incremental gains as it ages.
To better represent this relationship, we applied a natural logarithmic transformation to the age predictor
This transformation allows the predicted rate of strength development to decrease as concrete ages while maintaining a linear relationship between the transformed predictor and the response variable.
Following the transformation, training R² increased from 0.609 to 0.8133. This improvement suggests that the original model inadequately represented the relationship between curing age and compressive strength.

## Removal of Superplasticizer

Superplasticizer had a p-value of 0.131 in an earlier regression model, exceeding the significance threshold of 0.05.
Additionally, our correlation analysis revealed a correlation coefficient of approximately −0.65 between water and superplasticizer. This correlation can introduce multicollinearity, making it more difficult to estimate their individual relationships with compressive strength.
Removing superplasticizer resulted in:
•	Negligible changes in R² and MSE.
•	An approximately 18% reduction in the standard error of the water coefficient.
•	A simpler regression model with fewer predictors.
Therefore, superplasticizer was excluded from the final linear regression model. This does not necessarily indicate that superplasticizer has no effect on concrete strength.
