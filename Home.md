# Predicting Concrete Compressive Strength

CSE 2600 Final Project — Group 12

## Introduction
Concrete compressive strength is an important property in civil engineering because it determines how much compressive stress concrete can withstand before failure. Predicting this property can help engineers evaluate potential mixture designs before conducting physical strength tests, reducing unnecessary experimental work and material costs.

However, concrete strength depends on both its mixture composition and curing age. For example, two observations in our dataset with identical recorded ingredient quantities have compressive strengths of 40.27 MPa at 270 days and 41.05 MPa at 365 days. This illustrates why curing age should be considered alongside material composition and raises the question of whether a constant daily increase in strength is a reasonable modeling assumption.

In this project, we investigate how accurately concrete compressive strength can be predicted using eight predictors from the Concrete Compressive Strength Dataset. We compare two modeling approaches: multiple linear regression and random forest regression.

Multiple linear regression provides an interpretable baseline for examining the relationships between individual predictors and compressive strength, while random forest allows us to investigate more flexible prediction patterns and interactions between different mixture components.

## Table of Contents

1. [Dataset and Preprocessing](Dataset-and-Preprocessing)
2. [Modeling Methods](Modeling-Methods)
3. [Results and Comparison](Results-and-Comparison)
4. [Discussion and Future Work](Discussion-and-Future-Work)

## Source Code

- [Random Forest Regression Notebook](https://github.com/IanLEdu5/CSE2600-Group12-Final-Project/blob/main/concrete_rf.ipynb)
