# MilestoneGuard Survey Analysis

## Project Overview

This project explores survey responses collected from computing students about university group work. It focuses on task allocation, submission challenges, task dependencies, communication, milestone scheduling, and collaboration.

The analysis aims to understand common difficulties students experience when working on group projects and identify features that could support a smoother workflow through MilestoneGuard.

## Dataset

The dataset contains 151 student responses and 10 survey questions.

- Original format: Excel (`.xlsx`)
- Prepared format: CSV (`.csv`)
- Original dataset: 151 rows and 11 columns
- Questions 1–9: No missing responses
- Question 10: 36 responses and 115 unanswered responses

## Project Structure

```text
milestoneguard-survey-analysis/
│
├── data/
│   ├── raw/
│   │   └── AAU_Computing_Student_Group_Work_&_Workflow_Survey_Responses.xlsx
│   │
│   └── processed/
│       └── survey_responses_cleaned.csv
│
├── notebooks/
│   └── 01_data_understanding_cleaning.ipynb
│
└── README.md
```

## Phase 1: Data Understanding and Cleaning

### Work Completed

- Inspected dataset dimensions, columns, and data types.
- Examined missing values and duplicate records.
- Explored multiple-selection survey questions.
- Counted complete answer options independently where necessary.
- Investigated communication challenges and task dependencies.
- Grouped open-ended student suggestions into themes.
- Prepared an analysis-ready CSV dataset.
- Preserved the original survey responses.

### Key Data Quality Findings

- 151 survey responses were collected.
- No duplicate survey rows were identified.
- Questions 1–9 had no missing responses.
- Question 10 was optional and had 36 submitted responses.

## Tools and Libraries

- Python
- Pandas
- Jupyter Notebook
- Matplotlib (where applicable)

## Next Steps

- Develop visualizations to communicate survey findings.
- Explore patterns in student group-work experiences.
- Investigate relationships between task allocation, communication, and submission challenges.
- Identify insights that can inform MilestoneGuard feature development.