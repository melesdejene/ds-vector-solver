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

## Final Results

- **Original records:** 1,015
- **Final records:** 990
- **Columns:** 8
- **Duplicate rows remaining:** 0
- **Missing values remaining:** 0
- **Invalid dates remaining:** 0
- **Negative quantities remaining:** 0
- **Negative sales remaining:** 0
- **Incorrect sales records:** 0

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
│   └── data_cleaning.ipynb
│
├── src/
├── README.md
└── requirements.txt
```

## Tools Used

- Python
- Pandas
- Jupyter Notebook

## How to Run

1. Clone this repository.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Open the notebook:

```bash
jupyter notebook
```

4. Run `notebooks/data_cleaning.ipynb` from top to bottom.

## Current Status

The initial data cleaning stage is complete. I plan to expand this project by exploring additional data cleaning techniques and improving the workflow as I learn more.

---

*This project is part of my ongoing journey in Python and data analytics.*