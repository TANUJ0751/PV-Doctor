![PV Doctor · Streamlit · Plotly · pandas](docs/assets/readme/hero.svg)

<p align="center">
  <a href="#quickstart"><strong>Quickstart</strong></a> &nbsp; · &nbsp;
  <a href="#reading-the-graph"><strong>Chart key</strong></a> &nbsp; · &nbsp;
  <a href="app.py"><strong>Source</strong></a>
</p>

# PV Doctor

Explore photovoltaic plant performance by comparing measured **performance ratio (PR)** with a budget that decreases each year. The chart uses **global horizontal irradiance (GHI)** to color the observations.

## Reproduce the first month

The banner traces the 30-row mean of PR, sampled every sixth row after the first full window. The [source file](final_data.csv) contains **982 observations** from 1 July 2019 through 24 March 2022.

| Check | Expected value from the CSV |
| --- | --- |
| First date | 1 July 2019 |
| First daily PR | 69.5757 |
| First complete 30-row mean | 73.2919 on 30 July 2019 |
| Budget for that window | 73.9 |

Select 1–30 July 2019 and compare the last moving-average point with the table. The app filters dates before rolling, so moving the start date forward also changes the early averages.

## Quickstart

Run these commands from the repository root on macOS or Linux. In PowerShell, replace the activation line with `.\.venv\Scripts\Activate.ps1`.

### 1. Install dependencies

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

### 2. Start the app

```bash
python -m streamlit run app.py
```

Select start and end dates within [final_data.csv](final_data.csv) and click **Generate PR Graph**. Start with a long interval and then narrow the range around an unusual point.

## Reading the graph

![Date range → PR and GHI → Budget overlay](docs/assets/readme/workflow.svg)

| Chart element | Interpretation |
| --- | --- |
| PR observations | Individual values from the combined dataset |
| Moving average | A rolling window of 30 records, allowing shorter windows at the beginning |
| Budget line | A reference starting at 73.9 with a 0.8% annual reduction in the code |
| Point color | Irradiance band derived from GHI |

Compare the number of observations above budget with the selected period. A 30-row window can differ from 30 calendar days when data is missing.

[MainCode.ipynb](MainCode.ipynb) contains the data work. [app.py](app.py) reads the prepared CSV for the dashboard.

Created by **Tanuj Jain** as an assignment for **PV Doctor Private Limited**.
