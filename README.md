# Data-201---Final-Project
## Project description

This project predicts whether a patient in an HIV clinical trial will die or experience a clinical failure during follow-up.

The worst mistake in this case would be a false negative. A patient that need the treatment will not receive the necessary care.

## Data

- 2139 patients: 1618 censored (did not die within the time of observation) and 521 failure (death)
- No missing values
- **Predictors used:** trt, age, wtkg, hemo, homo, drugs, karnof, oprior, z30, prior, preanti, race, gender, Strat, symptom, cd40, cd80

## Methods

Two model were compared: **One neuron and Neuron Network**

- Baseline model: fit an logistic regression
- Neural network: Fit an MLPClassifier 

## Main Finding

Both models perfomed similiar, missing a lot of patients who had a failure. Because of the imbalance data, a model that always predicts "censored" would already reach a good accuracy on the test set, so I would not choose neither model before adjusting the predictors.
Tuning taught me that adding complexity to network does not help when the predictors are not balanced. With more hidden units, train accuracy went from 0.756 to 0.811 while test accuracy decreased from 0.757 to 0.731 (overfit). The leaning rate only changed the how fast the model trained, when 0.1 and 0.01 it converges before 300 but not how it predicts.
