# ML Weekly

Small machine learning projects to build and practise each week.

- [`1_GettingStarted/`](1_GettingStarted/README.md) has two beginner projects: predict student placement and predict whether a taxi ride has a recorded card tip.
- [`2_WorkingWithData/`](2_WorkingWithData/README.md) shows how to inspect a dataset, explore one column, and compare columns with plots.
- [`3_TrainTestSplit/`](3_TrainTestSplit/README.md) shows how to split taxi rides into training and test sets and check that they share no rows.
- [`4_ExtractingTheEssence/`](4_ExtractingTheEssence/README.md) explores scaling with age, salary and handwritten digits. Compare calculations by hand with scikit-learn.
- Each lesson's `data/` folder holds the CSV files its notebooks use.
- `1_GettingStarted/source/` is created when the placement notebook runs. It holds the saved model.

## How to run

Use Python 3.11 or newer. Open PowerShell in this folder and run:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyter lab
```

In JupyterLab, open a notebook inside any numbered folder. Select the **Python 3** kernel, then choose **Run > Run All Cells**. You can run each notebook from its own folder or the repository root.

Follow the folders and notebooks in number order, or open any lesson on its own. Each folder's README explains what you will learn. The CSV files are included, and the handwritten digits come with `mlxtend`.
