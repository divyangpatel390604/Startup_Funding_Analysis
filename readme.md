# Startup Funding Analysis

An exploratory data analysis (EDA) and visualization project exploring startup funding trends across sectors, cities, investment stages, and investors.

## Overview

This repository organizes data cleaning, statistical exploration, and visual analysis for startup funding records so funding patterns and outliers are easier to inspect and reproduce.

## Project Structure

```text
Startup_Funding_Analysis/
├── data/                 # Raw and processed funding datasets (add your dataset file here)
├── notebooks/            # Jupyter notebooks for cleaning, EDA, and visualization
├── src/                  # Reusable Python scripts or Streamlit/app code (if applicable)
├── requirements.txt      # Python dependencies
└── README.md             # Project documentation
```

*(Update the folder and file names above to match the exact files currently in your repository.)*

## Setup & Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/divyangpatel390604/Startup_Funding_Analysis.git
   cd Startup_Funding_Analysis
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv .venv
   # Windows (PowerShell / CMD)
   .venv\Scripts\activate
   # macOS / Linux
   source .venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

## Usage

* **Jupyter Notebooks:** Open your `.ipynb` analysis notebook in Jupyter Notebook, JupyterLab, or VS Code and run the cells from top to bottom.
* **Python / Streamlit App (if included):** Run your script or Streamlit app from the repository root:
  ```bash
  python your_script.py
  # or, if using Streamlit:
  streamlit run app.py
  ```

## Key Analysis Areas

* **Data Cleaning & Preprocessing:** Standardizing text fields, handling missing values and duplicates, and parsing multi-value columns (such as investors or cities).
* **Funding Trends & Distribution:** Comparing mean vs. median funding and spread (such as IQR) to account for skewed investment amounts and large outliers.
* **Breakdowns:** Exploring funding activity by sector/industry, city/location, funding stage, and top investors.

## Notes

* If you save intermediate cleaned DataFrames with lists or specific dtypes, `.pkl` (pickle) preserves types between steps, while `.csv` works well for final exports and sharing.
* Update the dataset path, exact script/notebook names, and package list in `requirements.txt` once you push or finalize your files.
