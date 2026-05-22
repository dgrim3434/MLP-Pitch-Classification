# Pitch Type Classifier

## Overview

This project builds a machine learning classifier that predicts the type of pitch thrown based on pitch-level features such as velocity, movement, spin rate, release location, handedness, and count context.

The goal is to create a scouting-focused model that can help identify pitcher tendencies without requiring coaches or analysts to manually review every pitch in a game. A model like this could support automated scouting reports, pitcher analysis, and pitch sequencing evaluation.

## Problem Definition

Pitch recognition is valuable in baseball analytics because different pitch types often have overlapping physical characteristics. For example, fastballs and sinkers can have similar velocities, while breaking balls may differ primarily through movement profile and spin behavior.

This project frames pitch classification as a supervised multi-class classification problem:

> Given a set of pitch characteristics, predict the pitch type.

The target variable is the pitch label, and the model is trained to classify each pitch into its correct pitch category.

## Data

The dataset used in this project was synthetically generated inside the notebook. This was done because reliable pitch-level MLB data was difficult to collect within the project timeline.

The synthetic dataset was designed to approximate realistic pitch characteristics, including differences in velocity, spin rate, horizontal movement, vertical movement, release position, pitcher handedness, and count situation.

Because the data is synthetic, the results should not be interpreted as real-world MLB model performance. Instead, the project demonstrates the full machine learning workflow: data generation, preprocessing, model training, hyperparameter tuning, evaluation, and interpretation.

## Features Used

The model uses pitch-level features including:

- Release speed
- Spin rate
- Horizontal movement
- Vertical movement
- Release position
- Pitcher handedness

Categorical features were encoded, and numerical features were processed through a preprocessing pipeline before model training.

## Modeling Approach

Two tree-based classification models were tested:

1. Random Forest Classifier
2. LightGBM Classifier

These models were selected because tree-based methods can capture non-linear relationships between pitch characteristics. This is important because pitch types are rarely separated by one variable alone. For example, pitch classification often depends on the interaction between velocity, spin rate, movement, and release profile.

A grid search was performed for each model using stratified cross-validation on the training data. This ensured that model selection was based only on training-set cross-validation performance while keeping the test set held out for final evaluation.

The final model was selected based on cross-validation weighted F1 score.

## Key Decisions

### Handling Missing Values

Rows with invalid or unusable values were removed when the values were not realistic for pitch data.

For missing values, care was taken to avoid data leakage. Pitch-specific imputation could leak information from the target class into the features, so preprocessing decisions were made within the modeling pipeline rather than using target-aware feature engineering.

### Feature Scaling

Although tree-based models do not require feature scaling, numerical features were standardized as part of the preprocessing pipeline. In this project, scaling slightly improved model performance, so it was kept in the final workflow.

### Evaluation Metric

Weighted F1 score was used as the primary evaluation metric.

This was chosen because pitch classification is a multi-class problem where both precision and recall matter. Weighted F1 also accounts for class imbalance by weighting each class by its support, making it more informative than accuracy alone.

## Results

Both models performed well during cross-validation.

| Model | Weighted F1 Score |
|---|---:|
| Random Forest | 0.898 |
| LightGBM | 0.895 |

The Random Forest model achieved the slightly higher weighted F1 score and was selected as the final model.

The most common classification issue was confusion between fastballs and sinkers. This is expected because those pitch types often share similar velocity and movement profiles. The model was still able to separate most pitch types effectively, but the fastball/sinker boundary remained the most difficult.

## Model Interpretation

Feature importance analysis showed that the model relied heavily on pitch characteristics such as velocity, movement, and spin-related features. This aligns with baseball intuition because pitch type is strongly influenced by the physical behavior of the ball after release.

The confusion matrix also showed that most errors occurred between pitch types with similar profiles, which suggests that the model learned meaningful structure rather than making random mistakes.

## Limitations

The biggest limitation of this project is that the data was synthetically generated. While the dataset was designed to mimic realistic pitch behavior, it does not fully capture the complexity, noise, and pitcher-specific variation found in real MLB tracking data.

Because of this, the model should be viewed as a proof of concept rather than a deployable scouting model.

Additional limitations include:

- Synthetic data may make the classification task cleaner than real-world data.
- Pitcher-specific tendencies were not deeply modeled.
- The model does not currently account for game situation, pitch sequencing, or previous pitch history.
- Results may not generalize to real Statcast data without retraining and validation.

## Future Improvements

The next step would be to replace the synthetic dataset with real pitch-level data from a source such as MLB Statcast.

Future improvements could include:

- Training on real MLB pitch tracking data
- Adding pitcher-specific features
- Including previous pitch sequence information
- Testing additional models such as XGBoost or CatBoost
- Performing more detailed error analysis by pitch type
- Building a dashboard for scouting report generation
- Evaluating model performance separately for each pitcher

## Conclusion

This project demonstrates an end-to-end machine learning workflow for pitch type classification. The final Random Forest model performed slightly better than LightGBM based on cross-validation weighted F1 score and was selected as the final model.

Although the use of synthetic data limits real-world conclusions, the project successfully shows how machine learning can be applied to pitch classification and scouting analysis.
