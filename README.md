# Credit-Risk-Portfolio-Analysis
Credit risk portfolio, delinquency (PAR/NPL), default, and data quality analytics built with Python on a simulated banking loan dataset.

# Credit Portfolio Monitoring Analysis

## Overview
This project analyzes a credit loan portfolio across 8 banking tables (loans, monthly snapshots, FX rates, etc.) to monitor portfolio quality, amortization, currency conversion, and exposure.

The code is portable and automatically finds the data files without manual path setup, even when extracted from a ZIP archive or placed in `Downloads`.

---

## Setup & Extracting ZIP Files

1. **Extract the ZIP file:** Right-click the `.zip` archive and select **Extract All** (or unzip it).
2. **Place the CSV files:** Put the `.csv` files in a `data/` folder inside the project directory (or keep them in your `Downloads` folder — the script searches there automatically).
3. **Install dependencies:**
   ```bash
   pip install pandas numpy


   ├── data/                        # CSV files (or sample data)
├── presentation/                # Presentation file (.pptx / .pdf)
├── 01_portfolio_analysis.ipynb  # Main analysis notebook
├── README.md                    # Project guide
└── .gitignore                   # Ignores large or local files
