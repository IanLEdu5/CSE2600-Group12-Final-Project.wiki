## Multiple Linear Regression

### Model Selection_

Multiple linear regression was selected as a baseline model for predicting concrete compressive strength because the response variable is continuous and several mixture components may contribute to its value. Additionally, linear regression allows us to interpret the direction and magnitude of the relationship between individual predictors and compressive strength while controlling for the other predictors.
The model was fitted using Ordinary Least Squares (OLS) through the Python statsmodels library. OLS estimates regression coefficients by minimizing the sum of squared differences between observed and predicted compressive strength.
Following the removal of duplicate observations, the dataset was randomly divided into an 80% training set and a 20% testing set using a random seed of 42.

### Feature Preprocessing_

Logarithmic Transformation of Age

The initial linear regression model assumed that each additional day of curing was associated with a constant increase in compressive strength. However, concrete generally develops strength more rapidly during earlier curing periods, with smaller incremental gains as it ages.
To better represent this relationship, we applied a natural logarithmic transformation to the age predictor
This transformation allows the predicted rate of strength development to decrease as concrete ages while maintaining a linear relationship between the transformed predictor and the response variable.
Following the transformation, training R² increased from 0.609 to 0.8133. This improvement suggests that the original model inadequately represented the relationship between curing age and compressive strength.

### Removal of Superplasticizer

Superplasticizer had a p-value of 0.131 in an earlier regression model, exceeding the significance threshold of 0.05.
Additionally, our correlation analysis revealed a correlation coefficient of approximately −0.65 between water and superplasticizer. This correlation can introduce multicollinearity, making it more difficult to estimate their individual relationships with compressive strength.
Removing superplasticizer resulted in:
•	Negligible changes in R² and MSE.
•	An approximately 18% reduction in the standard error of the water coefficient.
•	A simpler regression model with fewer predictors.
Therefore, superplasticizer was excluded from the final linear regression model. This does not necessarily indicate that superplasticizer has no effect on concrete strength.

## Random Forest Regression

### Model Selection

Random forest regression was selected as an alternative to multiple linear regression because concrete compressive strength may have nonlinear relationships with its predictors. The effects of individual materials may also depend on the amounts of other materials in the mixture.

For example, the relationship between water content and compressive strength may vary depending on the amount of cement used. Rather than assigning a single coefficient to water content, random forest can capture different patterns by splitting the data according to both water and cement content.

Random forest combines predictions from multiple decision trees. Each tree is trained on a bootstrap sample of the training data, and a random subset of predictors is considered at each split. The final prediction is calculated by averaging the predictions of all trees.

This combination helps reduce the variance associated with individual decision trees and makes the model less sensitive to variations in the training data.

### Feature Preprocessing

After removing 25 duplicate observations, the dataset contained 1,005 observations with eight predictors and one response variable. No missing values were identified.

Unlike the multiple linear regression model, random forest retained all eight original predictors, including superplasticizer and untransformed curing age. Since random forest uses decision trees, it does not require a linear relationship between the predictors and the response variable.

The dataset was divided into an 80% training set and a 20% testing set, resulting in 804 training observations and 201 testing observations. A random seed of 42 was used to maintain a reproducible data split consistent with the multiple linear regression model.

### Initial Model and Cross-Validation

The initial random forest model was implemented using the RandomForestRegressor class from the scikit-learn library.

The initial model used the following hyperparameters:

| Hyperparameter | Initial Value |
|---|---:|
| Number of trees | 100 |
| Maximum features per split | 6 |
| Maximum tree depth | 10 |
| Minimum samples per leaf | 1 |
| Bootstrap sampling | True |
| Random seed | 42 |

Five-fold cross-validation was performed on the training set. During each iteration, four folds were used to train the model and the remaining fold was used for validation. The mean squared errors from the five iterations were averaged to evaluate model performance.

The initial model achieved a cross-validation MSE of 29.30 MPa². This result was used as a baseline for further hyperparameter tuning.

### Hyperparameter Tuning

To improve predictive performance, we conducted a grid search over three hyperparameters: the number of trees, the number of candidate predictors considered at each split, and the maximum depth of each tree.

| Hyperparameter | Values Tested |
|---|---|
| n_estimators | 100, 300, 500 |
| max_features | 3, 6, 8 |
| max_depth | 10, 20, None |

A total of 27 parameter combinations were evaluated using five-fold cross-validation on the training set. The combinations were ranked according to their average cross-validation MSE, with lower values indicating better predictive performance.

The testing set was not used during hyperparameter selection and was reserved for evaluating the final model.


