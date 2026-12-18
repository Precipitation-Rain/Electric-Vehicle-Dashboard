# ⚡ Electric Vehicle Dashboard

An interactive Tableau dashboard on **150,000+ registered electric vehicles**, with every KPI and chart cross-checked in Pandas.

![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat&logo=plotly&logoColor=white)

## What it answers

- How fast is EV adoption growing?
- Which makes and models lead the market?
- How do battery electric (BEV) and plug-in hybrid (PHEV) vehicles compare?
- How many vehicles qualify for clean-fuel (CAFV) incentives?

## Key findings

Figures cover model years 2011 onwards (150,422 of 150,482 vehicles).

| Metric | Value |
|---|---|
| Total vehicles | 150,422 |
| Battery electric (BEV) | 116,750 (77.6%) |
| Plug-in hybrid (PHEV) | 33,672 (22.4%) |
| Average electric range | 67.8 miles |

- **Tesla dominates:** 68,943 vehicles, about 46% of the total and five times more than second-placed Nissan (13,497).
- **Growth is recent:** vehicles per model year rose from 11,294 in 2020 to 37,079 in 2023. Model year 2024 was incomplete when the data was published.
- **Two models lead:** Tesla Model Y (28,502) and Model 3 (27,709) make up over a third of all vehicles.
- **Read the average range with care:** 46% of vehicles have their range recorded as 0 because it was never researched. Among vehicles with a known range, the average is 126 miles.

| Vehicles by model year | Top 10 makes |
|---|---|
| ![Vehicles by model year](images/vehicles-by-model-year.png) | ![Top 10 makes](images/top-10-makes.png) |

## The Tableau dashboard

| Section | Detail |
|---|---|
| KPI cards | Total vehicles, average range, BEV count and share, PHEV count and share |
| Vehicles by model year | Area and line chart |
| Vehicles by state | Filled map |
| Top vehicles by make | Bar chart with an adjustable Top N |
| CAFV eligibility | Donut chart |
| Vehicles by model | Table |

Filters for CAFV eligibility, EV type, model and state sit in the sidebar. Clicking a model year, state or make filters the other charts.

## Project structure

```
├── data/
│   └── Electric_Vehicle_Population_Data.csv   # 150,482 rows, 17 columns
├── notebooks/
│   └── ev_analysis.ipynb                      # Pandas check of each KPI and chart
├── tableau/
│   ├── Electric Vehicle Dashboard.twb         # Tableau workbook
│   ├── EV Logo.png
│   └── Background.jpg
├── images/                                    # Charts used in this README
└── requirements.txt
```

## How to open it

**Dashboard:** open `tableau/Electric Vehicle Dashboard.twb` in Tableau. The workbook remembers the original file location, so when Tableau asks for the data, select `data/Electric_Vehicle_Population_Data.csv`. If the logo is missing, select `tableau/EV Logo.png`.

**Notebook:**

```bash
git clone https://github.com/Precipitation-Rain/Electric-Vehicle-Dashboard.git
cd Electric-Vehicle-Dashboard
pip install -r requirements.txt
jupyter notebook notebooks/ev_analysis.ipynb
```

## Dataset

[Electric Vehicle Population Data](https://catalog.data.gov/dataset/electric-vehicle-population-data), published by the Washington State Department of Licensing. 99.8% of the vehicles are registered in Washington, so the results describe that state and not the whole US.

## Author

**Rajvardhan Shewale** · [GitHub](https://github.com/Precipitation-Rain) · [LinkedIn](https://www.linkedin.com/in/rajvardhanshewale/) · [Portfolio](https://sites.google.com/view/rajvardhanshewale1771/home)
