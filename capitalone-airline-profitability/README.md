# Capital One Airline Profitability Challenge

End-to-end analysis exploring route profitability, breakeven insights, and KPI recommendations for an airline portfolio.  
This repository contains a reproducible Jupyter notebook, data-quality artifacts, visual outputs, and CSV summaries.

## 🔍 What’s inside
- **Source Code**: `Source Code/CapitalOne_Airline_Challenge.ipynb` (main analysis notebook)
- **Data Quality**: `Step 2/` and `Source Code/data_quality_report.md` (checks, metadata, and rules)
- **Results & Visuals**: `Step 3/` (plots + CSVs for breakeven, profit ranking, busiest routes, KPIs)

## 🧰 Tech stack
- Python (3.10+)
- pandas, numpy, matplotlib, ipywidgets (for interactive bits)

## 🚀 Quickstart
```bash
# 1) Clone your own repo (after you push this code)
git clone https://github.com/<your-username>/capitalone-airline-profitability.git
cd capitalone-airline-profitability

# 2) Create a virtual environment (recommended)
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

# 3) Install dependencies
pip install -r requirements.txt

# 4) Open the notebook
jupyter notebook "Source Code/CapitalOne_Airline_Challenge.ipynb"
```

## 📁 Repository structure
```
capitalone-airline-profitability/
├─ Source Code/
│  ├─ CapitalOne_Airline_Challenge.ipynb
│  └─ data_quality_report.md
├─ Step 2/
│  ├─ data_quality_report.md
│  ├─ metadata_definitions.md
│  └─ step2_data_quality_checks.md
├─ Step 3/
│  ├─ *.png                # visuals
│  ├─ *recommended*.csv    # recommendations
│  ├─ top_10_*.csv         # ranked lists
│  └─ data_quality_report.md
└─ README.md
```

## 📊 Highlight visuals
Some of the key outputs found in `Step 3/`:
- `q2_rev_vs_cost_tornado.png` – Revenue vs Cost tornado analysis  
- `q2_ranked_profit.png` – Ranked profitability across routes  
- `q4_breakeven_months.png` – Time to breakeven by route  
- `q5_kpi_framework.png` – KPI framework for sustained monitoring

## ✅ Data quality & governance
- Rules and checks documented in `Step 2/` and `Source Code/data_quality_report.md`  
- Metadata definitions in `Step 2/metadata_definitions.md`

## 🧭 Reproducibility notes
- Notebook uses only `pandas`, `numpy`, `matplotlib`, and `ipywidgets`.
- Keep raw data paths relative inside the notebook for portability.

## 🏷️ License
MIT — feel free to use/adapt with attribution.

## 🙋🏽‍♀️ Author
**Gayathri Kumar** — Data/Analytics & Visualization  
Reach me on LinkedIn or via email.
