# Extracting the essence of data

When we compare people by age and salary, a difference of 10,000 in salary can outweigh a difference of 10 years in age. Scaling puts the inputs in comparable units. These examples show how that changes the predictions a model makes.

1. [Scale age and salary by hand](1_Scaling.ipynb). Calculate the average and spread of each input using training rows. Apply those values to both sets and see how the plots change.
2. [Scale with scikit-learn](2_ScalingWithScikit.ipynb). Check that `StandardScaler` matches the manual calculation. Compare how scaling affects nearest neighbours and a decision tree.
3. [Scale handwritten digits](3_ScalingByNormalization.ipynb). Use `MinMaxScaler` to scale brightness values. See why a new value can exceed 1, then scale individual pixels using their known range of 0 to 255.

## How to run

Follow the [setup steps](../README.md#how-to-run), open any notebook and choose **Run > Run All Cells**. Each notebook works on its own.

The first two notebooks use `data/Social_Network_Ads.csv`. The third uses 5,000 MNIST digit images bundled with `mlxtend`.
