# Multi-Class Classification: One vs Rest and One vs One

## Project Overview

This project explores two fundamental strategies for solving multi-class classification problems: One vs Rest (OvR) and One vs One (OvO).

Using the Palmer Penguins dataset, the objective is to classify penguin species based on their physical measurements and compare the two classification strategies in terms of accuracy and execution time.

## Dataset

The project uses the Palmer Penguins dataset from Seaborn.

The dataset contains measurements and characteristics of three penguin species:

- Adelie
- Chinstrap
- Gentoo

**Features used:**
- `bill_length_mm`: Bill length in millimeters
- `bill_depth_mm`: Bill depth in millimeters
- `flipper_length_mm`: Flipper length in millimeters
- `body_mass_g`: Body mass in grams

**Target variable:**
- `species`: Penguin species

Missing values were removed before analysis.

## Objectives

- Explore and clean the Penguins dataset.
- Visualize penguin species using their physical measurements.
- Understand the One vs Rest and One vs One classification strategies.
- Implement both approaches using Logistic Regression.
- Evaluate classification performance using cross-validation.
- Compare model accuracy and execution time.

## Methodology

### 1. Data Preparation

The dataset was loaded into a Pandas DataFrame. Missing values were removed, and the remaining observations were used for classification.

### 2. Exploratory Data Analysis

The dataset was explored to identify the number of penguin species and the distribution of observations across classes.

A scatter plot of bill length and bill depth was created to visualize differences between species.

### 3. One vs Rest (OvR)

The One vs Rest strategy trains one binary classifier for each class. Each classifier distinguishes one target class from all remaining classes.

For three classes, three binary classifiers are trained.

### 4. One vs One (OvO)

The One vs One strategy trains a separate binary classifier for every pair of classes.

For three classes, three binary classifiers are trained. During prediction, the final class is selected through majority voting.

### 5. Model Evaluation

Both strategies were implemented using Logistic Regression and evaluated with five-fold cross-validation.

Accuracy and execution time were recorded to compare their performance.

## Key Concepts

- Multi-Class Classification
- One vs Rest (OvR)
- One vs One (OvO)
- Logistic Regression
- Cross-Validation
- Feature Scaling
- Model Evaluation
- Classification Accuracy
- Execution Time

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
Data-the_botanist/
│
├── Recap.ipynb
├── README.md
└── images/
```

## Conclusion

One vs Rest and One vs One provide two different approaches to multi-class classification.

One vs Rest separates each class from all other classes, while One vs One focuses on pairwise class comparisons.

When working with three classes, both strategies train three binary classifiers. Their performance can therefore be very similar.

The comparison highlights how the number of classes, model complexity, data distribution, and computational cost can influence the choice of a multi-class classification strategy.
