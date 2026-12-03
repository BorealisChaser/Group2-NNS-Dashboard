# Regional Nutritional Status in the Philippines

**DATA101 · Group 2**

An interactive dashboard for the National Nutrition Council (NNC), built from the **2023 National Nutrition Survey (NNS)** by DOST-FNRI. It shows where malnutrition is highest, which groups are most affected, and how their diets differ.

## View the dashboard

Download **`output/dashboard.html`** and open it in any web browser. No installation needed.

## Run the notebook

1. Install Python 3 and the packages:
   ```bash
   pip install -r requirements.txt
   ```
2. Put `2023 NNS_merged datasets.csv` in the same folder as the notebook. The dataset is not included because of its size.
3. Open `NNS_dashboard_notebook.ipynb` and click **Run All**.
4. The new dashboard is saved to `output/dashboard.html`.

## Files

| File | What it is |
|---|---|
| `NNS_dashboard_notebook.ipynb` | Analysis and dashboard generation (Python) |
| `dashboard_template.html` | Dashboard design (HTML/CSS/JavaScript) |
| `geo_regions.json` | Map shapes of the 17 regions |
| `output/dashboard.html` | The finished dashboard |
| `output/nns_summary.json` | Computed estimates |

## Data source

2023 National Nutrition Survey (NNS), DOST-FNRI. All estimates are survey-weighted.
