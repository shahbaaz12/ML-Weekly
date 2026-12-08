# ML Weekly

Small machine learning projects to build and practise each week.

- [`1_GettingStarted/`](1_GettingStarted/README.md) has two beginner projects: predict student placement and predict whether a taxi ride has a recorded card tip.
- `1_GettingStarted/data/` holds the small CSV files used by these projects.
- `1_GettingStarted/source/` is created when the placement notebook runs. It holds the saved model.

## How to run

Use Python 3.11 or newer. Open PowerShell in this folder and run:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyter lab
```

In JupyterLab, open a notebook inside `1_GettingStarted`. Select the **Python 3** kernel, then choose **Run > Run All Cells**. Read the notes with each step. The notebooks also work when the working folder is the repository root.

Start with `1_PlacementPrediction.ipynb`, then try `2_TaxiTipPrediction.ipynb`. Each notebook can run on its own. The data is included, so you do not need to download it separately.

See the [getting-started README](1_GettingStarted/README.md) for what each project teaches.
