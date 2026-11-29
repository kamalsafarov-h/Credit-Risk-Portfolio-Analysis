# Credit Risk Portfolio Analysis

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

## Project Structure

```text
├── data/                        # CSV datasets (or sample data)
├── credit_risk_portfolio_overview.pdf               # Presentation file (.pptx / .pdf)
├── 01_portfolio_analysis.ipynb  # Main analysis notebook
├── README.md                    # Project guide
└── .gitignore                   # Ignored local/large files
