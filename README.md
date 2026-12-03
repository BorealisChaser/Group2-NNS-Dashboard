# Regional Nutritional Status in the Philippines - dashboard build

An interactive dashboard from the 2023 National Nutrition Survey (NNS, DOST-FNRI).

## Run
1. Raw dataset (`2023_NNS_merged_datasets.csv`) is included. Can be replaced with newer data, but update CSV_NAME in Jupyter notebook if doing so
2. Open `NNS_dashboard_notebook.ipynb` and choose *Run all*.
3. Open `output/dashboard.html` in any browser (works offline).

## Files
| File | Purpose |
|---|---|
| `NNS_dashboard_notebook.ipynb` | EDA, core algorithms, validation, chart construction, dashboard generation (saved with outputs) |
| `dashboard_template.html` | dashboard page (HTML/CSS/JavaScript) with `__GEO_JSON__` and `__DATA_JSON__` placeholders |
| `geo_regions.json` | simplified region boundaries (SVG paths, 17 regions) |
| `reference/` | numbers and page of the delivered dashboard, used only to validate the notebook |
| `output/nns_summary.json` | survey-weighted estimates computed by the notebook |
| `output/dashboard.html` | the generated dashboard |

## Application Description
* Regional Nutritional Status in the Philippines is an interactive dashboard that uses data from the 2023 National Nutrition Survey (NNS) of DOST-FNRI. It enables users to explore differences in nutritional status, demographic and socioeconomic characteristics and dietary intake across regions via interactive map, charts and filters. With this, he NNC, particularly those involved in nutrition policy and program planning. The dashboard addresses the need for an easier way to explore and understand nutrition survey data. It helps users identify priority regions, vulnerable population groups, and differences in dietary intake to support nutrition planning and decision-making.

## Team
* Alberto, Dexter
* Bolido, Catherine
* Fajardo, Alexandrei Johann
* Maniego, Ma. Lynell
* Menodiado, Nico Angelo
* Velasco, Errol John
