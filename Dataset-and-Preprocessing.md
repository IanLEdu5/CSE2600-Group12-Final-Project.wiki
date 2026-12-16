# Dataset
## Overview
This project uses the [Concrete Compressive Strength Dataset](https://www.kaggle.com/datasets/elikplim/concrete-compressive-strength-data-set), compiled by Professor I-Cheng Yeh for the purpose of modeling the strength of high-performance concrete using artificial neural networks. It was donated to the UCI Machine Learning Repository and posted to Kaggle. The dataset consists of 1,030 observations and 9 columns.

## Features

### **Target Variable**
* _**concrete_compressive_strength (MPa):**_ The maximum compressive stress the concrete can handle before failing.

### **Predictor Variables**
* _**cement (kg/m³):**_ The main binding powder that holds concrete together.
* _**blast_furnace_slag (kg/m³):**_ A glassy byproduct of iron production sometimes used as a partial replacement for cement in concrete mixtures.
* _**fly_ash (kg/m³):**_ A byproduct collected from flue gases during coal burning sometimes used as a partial replacement for cement in concrete mixtures.
* _**water (kg/m³):**_ Reacts with cement, forming a hardening paste through the process of hydration.
* _**superplasticizer (kg/m³):**_ A chemical admixture used to make concrete flow more easily without needing to add more water.
* _**coarse_aggregate (kg/m³):**_ Large stones that typically make up the majority of a concrete mixture.
* _**fine_aggregate (kg/m³):**_ Smaller particles, such as sand or gravel, that typically make up the majority of a concrete mixture.
* _**age (days):**_ The time the concrete was allowed to cure before compressive strength was measured.

# Preprocessing
## Cleaning
Initial exploration of the data found no immediate issues with missing or invalid entries.

25 exact duplicate rows were also identified and removed to avoid these entries from having a disproportionate impact on model results.

A number of values of zero were identified, in the columns for blast_furnace_slag (471 zeros), fly_ash (566 zeros), and superplasticizer (379). There were no zeros in the target variable column, and as these are all supplementary materials (which reasonably would not be used in every mixture) and since it would be useful for our research question to take into account differences where these materials are and are not used, these zeros were considered valid and left as-is.

## Further Exploration
In order to get a better idea of the distribution and relationships between the variables, as well as where adjustments may have needed to be made depending on model results, they were visualized using histograms and a correlation heatmap.

### Histograms
<img width="700" alt="histogram" src="https://github.com/user-attachments/assets/c4805425-21af-42be-95ab-11ef1bc654e1" />

The measurements for the mixture components (cement, blast_furnace_slag, fly_ash, water, superplasticizer, coarse_aggregate, and fine_aggregate) fall within reasonable values for each respective material, especially considering data was collected intentionally to capture differences at what would be considered high- or low-end amounts for each material. The higher values for concrete_compressive_strength fall at about 77.30-82.60 MPa which is reasonable for high-strength concrete mixtures.

Age was flagged for further review due to the sparsity of observations beyond the very early end of the histogram. It was found that this is due to a vast majority of measurements being taken with respect to the standard curing ages used in the construction industry (primarily 28 days as the acceptance age for verifying compressive strength, along with 14 and 7 days as benchmarks for checking progress of the mixture, and 3 days for the initial hardening process where light footwork is permissible). As such, less data was available for later curing ages, but these entries were intentionally included and capped at 365 days to observe any further changes in compressive strength over time.

Blast_furnace_slag, fly_ash, superplasticizer, and age are right-skewed, with age showing the most extreme skew. This aligns with the context noted earlier, where supplementary materials (blast_furnace_slag, fly_ash, and superplasticizer) showed a high number of zeros, and a majority of observations for age fell at or below 28 days.

### Correlation Heatmap
<img width="700" alt="heatmap" src="https://github.com/user-attachments/assets/ce8efd39-10e2-4ddf-a15f-152fa01a4bf6" />

The correlation heatmap shows that concrete_compressive_strength has the strongest positive linear correlation with cement, at ~+0.49, followed by superplasticizer and age, both at ~-0.34. It has the strongest negative linear correlation with water at ~-0.27.

Notably, water has a strong negative linear relationship with superplasticizer at ~-0.65, suggesting there may be a non-linear relationship between these variables and concrete_compressive_strength.