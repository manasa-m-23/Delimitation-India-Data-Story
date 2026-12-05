# Delimitation in India: A Data Story

[![Research Platform](https://img.shields.io/badge/Platform-The%20LokLens-8c3839)](https://github.com/manasa-m-23/TheLokLens.github.io)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](notebooks/01_Delimitation.ipynb)
[![Report](https://img.shields.io/badge/Report-PDF-2b4743)](report/DELIMITATION%20IN%20INDIA.pdf)
[![License](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey)](LICENSE.md)

A data-driven policy analysis exploring demographic trends, Lok Sabha seat distribution, and parliamentary representation patterns across Indian states and union territories to inform the public policy debate surrounding **delimitation in India**.

> **Quick Links:** [Read the Full Report (PDF)](report/DELIMITATION%20IN%20INDIA.pdf) · [Open the Analysis Notebook](notebooks/01_Delimitation.ipynb) · [Explore the Datasets](data/)

---

## Research Question

> *How have demographic changes across Indian states influenced parliamentary representation and the public policy debate on delimitation in India?*

---

## Key Findings

- **Rapid National Population Growth (1950–2026):** India's population grew more than fourfold over seven decades—from **~357 million in 1950** to **~1.47 billion in 2026**—making frozen seat allocations increasingly central to representation debates.
- **Uneven Regional Growth:** Across 23 analyzed states and union territories, state population growth rates vary sharply (mean **8.66%**, range **3.0%–18.3%**). Northern and central regions such as **NCT of Delhi (18.3%)**, **Bihar (14.4%)**, and **Jharkhand (12.5%)** grew significantly faster than southern states like **Tamil Nadu (3.0%)**, **Andhra Pradesh (3.5%)**, **Telangana (3.5%)**, and **Kerala (4.0%)**.
- **Strong Overall Seat–Population Alignment:** Current Lok Sabha seats and estimated state population shares exhibit a very strong positive Pearson correlation (**r = 0.981** across 31 state/UT groupings, with seat counts ranging from **1 to 80**, mean **17.5**).
- **Nuances in Proportionality:** A descriptive **Representation Index** (`Lok Sabha Seats / Estimated Population Share`) highlights how smaller states and union territories (e.g., Arunachal Pradesh, Goa, Sikkim, Nagaland) hold higher per-capita representation relative to population share, underscoring that correlation alone does not capture constitutional and federal trade-offs.
- **Policy Implication:** Any future redistribution of Lok Sabha seats must balance demographic representation with federal equity, constitutional provisions, official census data, and Delimitation Commission frameworks.

---

## Repository Structure

```text
Delimitation-India-Data-Story/
├── data/
│   ├── Lokh Sabha seats.xlsx          # Current Lok Sabha seats & estimated population share (31 states/UTs)
│   ├── Pop Growth.csv                 # State/UT population growth rates (23 states/UTs)
│   └── Year and Population.xlsx       # India annual population time series (1950–2026)
├── images/
│   ├── Fig. No.1.png                  # India's Population Growth (1950–2026)
│   ├── Fig.No. 2.png                  # Population Growth Rate by State
│   ├── Fig. No. 3.png                 # Current Lok Sabha Seats by State
│   ├── Fig. No. 4.png                 # Population Share vs Lok Sabha Seats
│   ├── Fig.No. 5.png                  # Top 10 States by Estimated Population Share
│   └── Fig.No. 6.png                  # Representation Index by State/UT
├── notebooks/
│   └── 01_Delimitation.ipynb          # End-to-end Python data cleaning, statistics & visualizations
├── report/
│   └── DELIMITATION IN INDIA.pdf      # Published visual data story & policy brief
├── LICENSE.md                         # Content & publication license (CC BY-NC-ND 4.0)
└── README.md                          # Project overview and documentation
```

---

## Datasets

| File | Records | Description |
| :--- | :---: | :--- |
| [`Year and Population.xlsx`](data/Year%20and%20Population.xlsx) | 77 rows | Annual Indian population figures from 1950 to 2026 |
| [`Pop Growth.csv`](data/Pop%20Growth.csv) | 23 rows | State- and UT-level population growth rates (%) |
| [`Lokh Sabha seats.xlsx`](data/Lokh%20Sabha%20seats.xlsx) | 31 rows | Current Lok Sabha seat counts and approximate population shares (%) by state/UT |

---

## Methodology & Tools

- **Statistical Methods:** Descriptive statistics, Pearson correlation (`r`), and a custom descriptive **Representation Index** (`Current Lok Sabha Seats / Estimated Population Share`).
- **Tools & Libraries:** Python, Pandas, NumPy, Matplotlib, Plotly, Google Colab, and Canva (for report layout).

---

## Visualizations

| India's Population Growth (1950–2026) | Population Growth Rate by State |
| :---: | :---: |
| ![India's Population Growth](images/Fig.%20No.1.png) | ![Population Growth Rate by State](images/Fig.No.%202.png) |

| Current Lok Sabha Seats by State | Population Share vs. Lok Sabha Seats |
| :---: | :---: |
| ![Current Lok Sabha Seats](images/Fig.%20No.%203.png) | ![Population Share vs Lok Sabha Seats](images/Fig.%20No.%204.png) |

| Top 10 States by Population Share | Representation Index by State/UT |
| :---: | :---: |
| ![Top 10 States by Population Share](images/Fig.No.%205.png) | ![Representation Index by State/UT](images/Fig.No.%206.png) |

---

## Reproducing the Analysis

1. Clone the repository:
   ```bash
   git clone https://github.com/manasa-m-23/Delimitation-India-Data-Story.git
   cd Delimitation-India-Data-Story
   ```
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib plotly openpyxl jupyter
   ```
3. Launch [`notebooks/01_Delimitation.ipynb`](notebooks/01_Delimitation.ipynb) in Jupyter or Google Colab (ensure the files from `data/` are in the working directory or update the file paths to `../data/...`).

---

## Publication & License

Published under **The LokLens** — an independent public policy research and data storytelling initiative by **Manasa M.**

All reports, data stories, infographics, and written materials are licensed under the **Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License (CC BY-NC-ND 4.0)**. See [`LICENSE.md`](LICENSE.md) for full terms.

© 2026 Manasa M. – The LokLens
