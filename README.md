
# Hospital Operations & Patient Flow Analysis

## Overview

An end-to-end data analytics project focused on analyzing hospital operations, patient flow, resource utilization, and financial performance. Using Python and Pandas, the project transforms raw hospital data into structured, analysis-ready datasets to identify operational patterns and support data-driven decision-making.

The project begins with 100,000 records across 46 columns and follows a structured workflow involving data cleaning, validation, transformation, and operational analysis.

## Objectives

- Analyze patient waiting times and hospital length of stay.
- Evaluate appointment attendance, cancellations, and no-shows.
- Monitor bed occupancy and resource utilization.
- Examine laboratory and procedure operations.
- Analyze staffing and shift patterns.
- Identify billing inconsistencies and financial discrepancies.
- Improve data quality through systematic preprocessing and validation.

## Tech Stack

- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
- **Environment:** Jupyter Notebook
- **Data Formats:** Excel, CSV

## Repository Structure

```text
Hospital-Operations-Patient-Flow-Analysis/
│
├── Hospital_data.xlsx
├── clean.ipynb
├── Hospital_Cleaned_Data.csv
├── Hospital_Exception_Records.csv
├── Transform.ipynb
├── Hospital_Final_Data.csv
└── README.md
```

## Dataset

The original dataset contains 100,000 records and 46 columns covering:

- Patient and encounter information
- Appointments and admission records
- Emergency department and triage timestamps
- Laboratory tests and results
- Medication and procedure records
- Bed inventory and staffing information
- Billing and payment details

## Data Processing Workflow

### 1. Data Cleaning & Preprocessing

Implemented in `clean.ipynb`.

- Standardized identifiers, timestamps, and categorical values.
- Handled missing values and duplicate records.
- Standardized laboratory measurement units.
- Applied patient privacy measures to analytical exports.
- Validated operational timestamps and financial records.
- Separated problematic records for further investigation.

### 2. Data Transformation & Analysis

Implemented in `Transform.ipynb`.

- Prepared operational metrics and analytical features.
- Analyzed appointment performance and patient waiting times.
- Calculated patient length of stay.
- Evaluated bed occupancy and ward operations.
- Examined laboratory workload and procedure cancellations.
- Analyzed staffing patterns and billing reconciliation.
- Prepared aggregated datasets for operational reporting.

## Generated Outputs

| File | Description |
|---|---|
| `Hospital_Cleaned_Data.csv` | Cleaned and standardized hospital dataset. |
| `Hospital_Exception_Records.csv` | Records flagged for operational or financial inconsistencies. |
| `Hospital_Final_Data.csv` | Final transformed dataset for further analysis. |

## Key Analytical Areas

| Area | Analysis |
|---|---|
| Patient Flow | Waiting time, triage time, length of stay |
| Appointments | Attendance, cancellation, no-show rates |
| Bed Management | Occupancy and bed availability |
| Ward Operations | Admissions, discharges, transfers |
| Laboratory | Test volume and result status |
| Staffing | Shift duration and coverage patterns |
| Procedures | Cancellation rates and reasons |
| Finance | Billed amount, paid amount, outstanding balance |

## Installation & Usage

**1. Clone the repository**

```bash
git clone https://github.com/PoojaraniSahu/Hospital-Operations-Patient-Flow-Analysis.git

cd Hospital-Operations-Patient-Flow-Analysis
```

**2. Install dependencies**

```bash
pip install pandas numpy matplotlib seaborn openpyxl jupyter
```

**3. Launch Jupyter Notebook**

```bash
jupyter notebook
```

**4. Execute notebooks in order**

1. Run `clean.ipynb` to clean and validate the original dataset.
2. Run `Transform.ipynb` to perform further transformations and generate the final analytical dataset.

Ensure that the source Excel file and generated CSV files are available in the project directory.

## Skills Demonstrated

- Python Programming
- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Data Validation and Quality Checks
- Feature Engineering
- Data Transformation
- Statistical Analysis
- Data Aggregation
- Healthcare Operations Analytics

## Conclusion

This project demonstrates how raw hospital operational data can be transformed into structured, analysis-ready datasets. It provides an analytical foundation for understanding patient flow, resource utilization, operational efficiency, and financial consistency to support data-driven healthcare management.

---

**Technologies:** Python | Pandas | NumPy | Matplotlib | Seaborn | Jupyter Notebook
