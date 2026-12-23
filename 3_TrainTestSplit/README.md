# Train-test split

Can a model use a taxi fare to predict whether a rider left a card tip? To check how well it handles new rides, we first set some rides aside.

In [Why split the data?](1_WhyTrainTestSplit.ipynb), split 5,000 New York City taxi rides into 4,000 training rides and 1,000 test rides. Check that the sets have no rows in common and compare the share of recorded tips in each set.

Follow the [setup steps](../README.md#how-to-run), open the notebook and choose **Run > Run All Cells**. The taxi records are included in `data/yellow_taxi_card_tips.csv`.

To see how a decision tree performs on the same split, try the [taxi tip prediction project](../1_GettingStarted/2_TaxiTipPrediction.ipynb).
