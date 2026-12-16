# ML Weekly

Small machine learning projects to build and practise each week.

- [`1_GettingStarted/`](1_GettingStarted/README.md) has two beginner projects: predict student placement and predict whether a taxi ride has a recorded card tip.
- [`2_WorkingWithData/`](2_WorkingWithData/README.md) shows how to inspect a dataset, explore one column, and compare columns with plots.
- Each lesson's `data/` folder holds the CSV files its notebooks use.
- `1_GettingStarted/source/` is created when the placement notebook runs. It holds the saved model.

## How to run

Use Python 3.11 or newer. Open PowerShell in this folder and run:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyter lab
```

In JupyterLab, open a notebook inside either numbered folder. Select the **Python 3** kernel, then choose **Run > Run All Cells**. Read the notes with each step. The notebooks also work when the working folder is the repository root.

Start with `1_PlacementPrediction.ipynb`, then try `2_TaxiTipPrediction.ipynb` in `1_GettingStarted`. Next, work through notebooks 1, 2, and 3 in `2_WorkingWithData`. Each notebook can run on its own. The data is included, so you do not need to download it separately.

See the [getting-started README](1_GettingStarted/README.md) and [working-with-data README](2_WorkingWithData/README.md) for what each notebook teaches.
