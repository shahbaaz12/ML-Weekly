# Working with data

Learn what is in a dataset before choosing how to clean it or train a model. These notebooks use small tables and plots to answer three questions.

1. [`1_UnderstandingData.ipynb`](1_UnderstandingData.ipynb): What are we working with? Check Titanic passenger records, column types, missing values, duplicate rows, and simple relationships with survival.
2. [`2_ExploringColumns.ipynb`](2_ExploringColumns.ipynb): How is each column made up? Compare group counts, port shares, and passenger ages.
3. [`3_ComparingColumns.ipynb`](3_ComparingColumns.ipynb): How do columns relate? Compare bills and tips, passenger groups and survival, and flight totals over time.

## How to run

Follow the [setup commands in the main README](../README.md#how-to-run). If you already have the environment, run the install command again to add Seaborn, the library used for these plots.

Open a notebook, select **Python 3**, and choose **Run > Run All Cells**. Follow the order above when learning. Each notebook also runs on its own, from this folder or the repository root.

## Included data

- `data/titanic/Titanic-Dataset.csv`: 891 Titanic passenger records. Copied from the source lesson's local Kaggle dataset (`yasserh/titanic-dataset`).
- `data/tips/tips.csv`: 244 restaurant bills and tips. Copied from the source lesson's local tips data, also used by Seaborn.
- `data/flights/flights.csv`: monthly airline passenger counts from 1949 to 1960, in thousands. Copied from the local `pandas-guide/assets/working-with-data/flights.csv`, the same example used by Seaborn.

All three files are included. Running the notebooks does not need a Kaggle account or a data download. The notebooks were adapted from lessons 1, 2, and 3 in `100DaysOfMl/2_WorkingWithData`.
