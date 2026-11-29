# CleanTrack – Data Cleaning with Python

## About the Project

CleanTrack is a practical data cleaning project built with Python and Pandas. The goal was to take a messy orders dataset, identify common data quality issues, and turn it into a clean dataset that is ready for further analysis.

I used this project to practice real-world data cleaning techniques and understand how to handle inconsistent and incomplete data.

## Dataset

The original dataset contains **1,015 rows and 8 columns**, including:

- Order ID
- Customer ID
- Order Date
- Product
- Quantity
- Sales
- Region
- Status

The dataset contains missing values, duplicate records, inconsistent text formatting, invalid dates, and incorrect numerical values.

## Data Cleaning Process

The following tasks were completed:

1. Inspected the dataset using Pandas.
2. Identified missing values and examined their distribution.
3. Handled missing quantities and sales using known product prices.
4. Replaced missing customer IDs and regions with `"Unknown"`.
5. Removed duplicate records.
6. Standardized product, region, and status values.
7. Converted order dates into datetime format.
8. Removed records with invalid dates.
9. Corrected invalid quantities and sales values.
10. Validated the cleaned dataset.

## Initial Cleaning Results

- Original records: 1,015
- Final records: 990
- Columns: 8
- Duplicate rows remaining: 0
- Missing values remaining: 0
- Invalid dates remaining: 0
- Negative quantities remaining: 0
- Negative sales remaining: 0
- Incorrect sales records: 0

## Advanced Data Quality Assessment

A second phase of the project focused on deeper data quality validation.

- **Duplicate investigation:** Checked duplicate customer IDs, order IDs, and combinations of customer ID, order date, and product. Repeated customer IDs were treated as legitimate transactions.
- **Outlier detection:** Applied the IQR method to sales and quantity.
- **Sales outlier investigation:** Investigated 24 potential sales outliers. All were legitimate Laptop transactions and were retained.
- **Quantity validation:** No potential quantity outliers were detected.
- **Categorical validation:** Verified product, region, and status values against expected categories.
- **Visualization:** Created a Matplotlib boxplot to visually inspect the sales distribution.

### Advanced Data Quality Results

- Records assessed: 990
- Missing values: 0
- Duplicate rows: 0
- Duplicate order IDs: 0
- Invalid categorical values: 0
- Sales outliers: 24 (investigated and retained)
- Quantity outliers: 0

No additional corrections or removals were required during the advanced data quality assessment.

## Project Structure

```text
cleantrack/
│
├── data/
│   ├── raw/
│   │   └── cleantrack_dirty_orders.csv
│   └── processed/
│       └── clean_orders.csv
│
├── notebooks/
│   ├── data_cleaning.ipynb
│   └── _advanced_quality/
│       └── advanced_quality.ipynb
│
├── src/
├── README.md
└── requirements.txt
```

## Tools Used

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## How to Run

1. Clone this repository.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Run the notebooks in order:
   - `notebooks/data_cleaning.ipynb`
   - `notebooks/_advanced_quality/advanced_quality.ipynb`

## Current Status

The initial data cleaning and advanced data quality assessment phases are complete. The resulting dataset is clean and validated for the issues examined in this project.

## Future Work

The next step is to use the cleaned dataset for exploratory data analysis in a separate project.

---

*This project is part of my ongoing journey in Python and data analytics.*