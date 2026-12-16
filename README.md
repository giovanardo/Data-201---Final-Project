# Data-201---Final-Project
## Project description

This project predicts whether a patient in an HIV clinical trial will die or experience a clinical failure during follow-up.

Dataset can be found in this link: https://archive.ics.uci.edu/dataset/890/aids+clinical+trials+group+study+175

The worst mistake in this case would be a false negative. A patient that need the treatment will not receive the necessary care.

## Data

- 2139 patients: 1618 censored (did not die within the time of observation) and 521 failure (death)
- No missing values
- **Predictors used:** trt, age, wtkg, hemo, homo, drugs, karnof, oprior, z30, prior, preanti, race, gender, str2, Strat, symptom, cd40, cd80

## Methods

Two model were compared: **One neuron and Neuron Network**

- Baseline model: fit an logistic regression
- Neural network: Fit an MLPClassifier 

## Main Finding

Both models had a similar test accuracy (0.755 and 0.748), close to the 0.756 of always predicting "censoring", because the classes are imbalanced. I would use the final neural network because it caught more of the failures (recall 0.208 against 0.131), although it still misses about 79% of them.

Tuning taught me that adding complexity to network does not help when the predictors are not balanced. With more hidden units, train accuracy went from 0.756 to 0.811 while test accuracy decreased from 0.757 to 0.731 (overfit). The learning rate mostly changed how fast and how stably the network learned: 0.0001 was too slow, 0.1 was unstable, and 0.01 converged fastest. One limitation is that the data come from a single trial with 2139 patients, so the model may not work for newer treatments. Before using it in the real world I would want more recent data from other hospitals.
