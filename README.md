# University Admissions Yield: Data Preparation Pipeline

End-to-end Python (`pandas`) data cleaning and feature engineering pipeline on 15,143 university admissions records (Fall 2017–Fall 2021) to prepare data for binary enrollment-yield classification (`Decision`: 1 = enrolled, 0 = did not enroll).

*Note: Raw institutional datasets (`TU.csv`, `Regions.csv`) are excluded from this repository to respect data privacy.*

## Project Goal
Admissions teams need reliable data to forecast enrollment yield. This pipeline audits and transforms 69 raw attributes into a clean, modeling-ready training dataset (`TUtrain`, 10,000 rows) with documented business rules for every variable.

## Key Engineering Highlights
- **Leakage Prevention:** Isolated all imputation, scaling, and categorical binning rules strictly to the training partition (`TUtrain`).
- **Dimensionality Reduction:** Eliminated zero-variance fields (`Admit Type`), administrative noise (`Staff Assigned Name`), redundant test sub-scores, and extreme-sparsity columns (>85–99% missingness across secondary/tertiary high school and sport records).
- **Test-Score Harmonization:** Built an SAT-to-ACT concordance lookup dictionary to unify multi-generational test formats into a single `ACT Composite` feature.
- **Feature Engineering:** Created applicant engagement velocity intervals (`Submit_FirstSource`, `Submit_Inquiry`), percentage-based class rank (`School 1 Top Percent in Class`) imputed by `Academic Index` tier, and macro-geographic regions mapped from postal geomarket prefixes.
- **High-Cardinality Consolidation:** Grouped sparse levels (<100 observations / <1% of training data) across `Race`, `Religion`, `Academic Interest 1/2`, `First Source Summary`, and `Merit Award` to reduce overfitting.

## Files
- `university_data_prep.ipynb` — Full Python data cleaning and feature engineering notebook
- `university_data_methodology.pdf` — Variable-by-variable methodology report and documentation *(remove this line if you didn't upload the PDF)*

## Tech Stack
- **Python 3.13** (`pandas`)
- **Jupyter Notebook**
