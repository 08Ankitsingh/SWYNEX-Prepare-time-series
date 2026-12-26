# SWYNEX – ML Engineer Internship

## Task 01: Prepare Time Series

### Project Overview
This project focuses on preparing a simulated demand forecasting dataset for time-series analysis.

The objective is to sort records by SKU and date, detect missing dates, validate the dataset and generate a clean time-series output.

### Dataset Information
The supplied dataset contains 160 records and 4 columns.

| Column | Description |
|---|---|
| date | Date of observation |
| sku | Product identifier |
| units | Units sold |
| promotion | Promotion indicator (0 or 1) |

The dataset contains three unique SKUs.

### Tools and Technologies
- Python
- Pandas
- NumPy
- Jupyter Notebook

### Work Performed
1. Loaded and inspected the original dataset.
2. Checked missing values and duplicate records.
3. Created a separate initial working copy.
4. Converted the date column into datetime format.
5. Validated the input data.
6. Sorted records by SKU and date.
7. Detected missing dates within each SKU.
8. Generated the cleaned time-series dataset.
9. Performed three validation tests.

### Results
- Total records: 160
- Unique SKUs: 3
- Missing values: 0
- Duplicate SKU-date combinations: 0
- Missing dates within observed SKU ranges: 0

No missing dates were detected within the observed date range of each SKU. Therefore, no missing values were artificially filled.

### Validation
Three test cases were performed:

| Test ID | Test Case | Result |
|---|---|---|
| T01 | Normal input | PASS |
| T02 | Empty input | PASS |
| T03 | Constraint violation | PASS |

### Assumptions
- Dates must be valid.
- SKU identifiers must not be empty.
- Units must be non-negative whole numbers.
- Promotion values must be either 0 or 1.
- Each SKU-date combination must be unique.
- Missing dates are detected but not automatically filled.
- Future sales values are not used to estimate missing values.

### Project Structure
```text
SWYNEX-Prepare-time-series/
│
├── input/
│   ├── practice-data.csv
│   ├── data-dictionary.csv
│   └── validation-template.csv
│
├── output/
│   ├── initial_working_copy.csv
│   ├── cleaned_time_series.csv
│   ├── gap_report.csv
│   └── validation-template-completed.csv
│
├── evidence/
│   ├── dataset-inspection.png
│   ├── sorted-data.png
│   ├── gap-detection.png
│   └── validation-results.png
│
├── prepare_time_series.ipynb
└── README.md
```

### How to Run
1. Install Python and the required libraries.
2. Install dependencies using:
   `pip install pandas numpy matplotlib jupyter`
3. Open the project folder in Jupyter Notebook.
4. Open `prepare_time_series.ipynb`.
5. Run all notebook cells in order.
6. Check the generated files in the output folder.

### Limitations
This project uses a fictional practice dataset. It focuses on time-series preparation and validation; no forecasting model has been developed.

### Conclusion
The supplied dataset was successfully inspected, validated and sorted by SKU and date. Gap detection confirmed that no missing dates were found within the observed range of each SKU. The cleaned dataset and validation evidence were generated as part of the assignment.