# Getting started

These projects show the basic machine learning steps: read data, keep some rows for testing, train a model, and check its guesses on those test rows. A model learns patterns from examples.

## 2. Placement prediction

Open [`2_PlacementPrediction.ipynb`](2_PlacementPrediction.ipynb). Use a student's CGPA (average college grade) and IQ score to predict the placement label in this small practice dataset. `1` means placed; `0` means not placed.

You will explore the data, split it, scale the inputs, train logistic regression, and check the results. Logistic regression predicts one of two labels. The final plot shows the areas where the model chooses each label.

The notebook reads `data/placement.csv` and saves `source/model.pkl`. The saved file includes both the scaler and the model, so new CGPA and IQ values receive the same scaling. Saving the file is a first step towards using the model elsewhere; it does not start a website or service.

## 3. Taxi tip prediction

Open [`3_TaxiTipPrediction.ipynb`](3_TaxiTipPrediction.ipynb). Use the fare to predict whether a taxi ride has a recorded card tip. `True` means a tip was recorded; `False` means none was recorded. This does not tell us whether someone left a cash tip.

The notebook reads `data/taxi_tips/yellow_taxi_card_tips.csv`, trains a decision tree, and compares its guesses with always choosing the most common answer. A decision tree learns a set of questions about the input. The results table shows which guesses were right and wrong for each answer.

## How to run

Follow the [setup commands in the main README](../README.md#how-to-run). Open either notebook and run its cells from top to bottom. Both datasets were copied from the local `100DaysOfMl` lessons; the original notebooks and data were left unchanged.

These are small learning examples. Their scores describe these test rows and do not establish how well the models would work with new populations or datasets.
