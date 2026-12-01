# CSEE 2025 Basic Mathematics Performance Analysis — Dar es Salaam Region

An end-to-end Data Engineering and Analytics pipeline built to extract, process, validate, and analyze **NECTA CSEE 2025 Basic Mathematics** examination results across all registered secondary schools in **Dar es Salaam, Tanzania**.

---

## Project Overview
Commissioned as a consulting case study for the **Regional Education Officer (REO) — Dar es Salaam**, this project transforms raw semi-structured NECTA HTML result pages into a validated **Analytical Data Store (ADS)** to support evidence-based educational policy and resource allocation.

### Key Business Questions Answered
1. **Top 5 Best-Performing Secondary Schools** in Basic Mathematics (ranked by credit pass rate **Grades A–C**, tie-broken by lowest subject GPA).
2. **Bottom 5 Lowest-Performing Secondary Schools** in Basic Mathematics requiring targeted academic intervention.
3. **Overall Regional Performance Summary** for Dar es Salaam in 2025 (total candidates sat, A–C credit pass rate, A–D pass rate, failure rate, and regional GPA).

---

## Big Data Architecture Mapping

| Architecture Stage | Implementation & Tools |
| :--- | :--- |
| **Data Source** | NECTA CSEE 2025 National Results Portal (`HTML` pages) |
| **Data Ingestion** | Python `requests` + `ThreadPoolExecutor` (concurrent, rate-limited fetching) |
| **Raw Data Lake** | Local filesystem (`data_lake/raw_html/`) storing immutable `.htm` pages *(excluded from Git via `.gitignore`)* |
| **ETL & Validation** | `BeautifulSoup4`, `re`, and `pandas` (parses candidate grades, computes metrics, and cross-validates against NECTA official summary tables with `0.0` GPA error) |
| **Analytical Data Store (ADS)** | `sqlite3` relational database (`.db`) and cleaned `.csv` datasets (`school_math` & `candidates` tables) |
| **Analytics & Reporting** | Jupyter Notebook (`CSEE2025_DarEsSalaam_Maths_Analysis.ipynb`) |

---

## Repository Structure
```text
DarEsSalaam_maths_analysis_2025/
├── CSEE2025_DarEsSalaam_Maths_Analysis.ipynb   # Complete ETL, validation, and analysis notebook
├── ads/                                        # Analytical Data Store (.db SQLite database & .csv tables)
├── .gitignore                                  # Excludes raw HTML files and checkpoints
└── README.md                                   # Project documentation
```

---

## How to Run Locally
1. Clone this repository:
   ```bash
   git clone https://github.com
   cd DarEsSalaam_maths_analysis_2025
   ```
2. Install required packages:
   ```bash
   pip install requests pandas beautifulsoup4 tqdm ipywidgets
   ```
3. Open `CSEE2025_DarEsSalaam_Maths_Analysis.ipynb` in JupyterLab or VS Code and run the cells. *(Note: The pre-built Analytical Data Store is already included in `ads/` so analysis queries can be run immediately without re-scraping NECTA.)*
