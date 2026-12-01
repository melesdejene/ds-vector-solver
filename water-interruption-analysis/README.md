## Phase 1 — Understanding and Cleaning the Survey Data

Today, I started working with the questionnaire responses collected for MilestoneGuard. Before jumping into visualizations or drawing conclusions, I wanted to understand the dataset, check its quality, and make sure the responses were properly prepared for analysis.

### What I worked on

- Explored the dataset to understand its structure, columns, and data types.
- Checked for missing values and duplicate records.
- Investigated the multiple-choice questions, especially those where respondents selected more than one option.
- Counted individual selections without accidentally splitting answer choices that contained commas.
- Reviewed the open-ended suggestions to identify recurring ideas and possible features for MilestoneGuard.

### A few things I found

- The survey contains **151 responses**.
- No duplicate rows were found.
- Questions 1–9 had no missing responses.
- Question 10 was optional, and 36 students shared additional suggestions.
- Students showed interest in features such as fair task distribution, progress tracking, deadline reminders, contribution tracking, and better file management.

One important thing I learned during cleaning was that splitting responses by commas is not always reliable. Some answer choices already contained commas, so I used complete-option matching to count selections accurately.

### Files prepared

- `milestoneguard_survey_cleaned.csv`
- `q10_thematic_analysis.csv`

### What's next?

With the initial cleaning complete, I'm ready to move into Exploratory Data Analysis (EDA). The next step is to visualize the responses, compare student preferences, and identify which problems MilestoneGuard should prioritize addressing.