# Data Cleaning with Pandas

## Project Overview

This project cleans and analyzes a shark attack dataset using Python, Pandas, and Jupyter Notebook. The goal is to prepare the data for analysis and use it to support business recommendations for a surf-related activity company.

The notebook starts from the already cleaned CSV file for country and state:

`shark_attacks_clean_country_state.csv`

From that starting point, the project continues cleaning the remaining columns, standardizing categories, creating grouped variables, and building pivot tables to analyze risk by country, state, season, activity, and time of day.

## Repository Contents

- `shark_attacks_cleaning_analysis_final.ipynb` - Final Jupyter Notebook with the full working code.
- `shark_attacks_clean_country_state.csv` - Input CSV used by the notebook. This file already has cleaned country and state values.
- `presentation_slides.txt` - Link to the presentation slides.
- `README.md` - Project explanation and summary of the cleaning and analysis steps.

## Tools Used

- Python
- Pandas
- NumPy
- RapidFuzz
- Regular expressions
- Jupyter Notebook

## Cleaning Steps

The notebook applies the following cleaning and preparation steps:

1. Loads the already cleaned country/state CSV file.
2. Converts the `year` column to integer format.
3. Standardizes the `type` column by lowercasing values and grouping unclear categories such as invalid, questionable, sea disaster, unverified, and under investigation into `unconfirmed`.
4. Reclassifies `watercraft` as `unprovoked` based on the project interpretation.
5. Removes the `species` column because it contains many missing or inconsistent values and is not central to the analysis.
6. Cleans the `fatal y/n` column by trimming spaces, lowercasing values, correcting non-standard labels, filling unclear records as `unknown`, and renaming the column to `fatal`.
7. Reviews injury descriptions to manually reduce the number of `unknown` fatality values where the text provides enough evidence.
8. Cleans the `activity` column by trimming spaces, lowercasing text, replacing undisclosed values, splitting combined activities, and correcting similar or misspelled activity names.
9. Uses RapidFuzz to help identify similar activity labels before manually standardizing repeated activity categories.
10. Extracts the month from the original `date` column and creates a new `month` column.
11. Drops the original `date` column after extracting the month.
12. Groups detailed activities into broader categories such as surfing, swimming, fishing, diving, boating, and other.
13. Creates season labels based on country and month.
14. Cleans and classifies the `time` column into time-of-day groups such as Morning, Afternoon, Evening/Night, and Unknown.

## Analysis Focus

The analysis focuses on questions that help guide business decisions:

- Which countries and states have the highest number of shark attack incidents?
- How do fatality rates compare between locations?
- Which activity groups are most common?
- Which activities have higher fatality rates?
- Which seasons show more or fewer incidents?
- Which U.S. states are most relevant for surf-related operations?
- How does time of day affect the analysis, especially for Florida surfing incidents?

## Time-of-Day Deep Dive

The latest notebook adds a focused time-of-day analysis. It first checks the quality of the `time` column, including missing values and inconsistent formats. Then it creates a `time_of_day` variable to group records into broader time categories.

Because time of day is most useful after choosing a specific operating location and activity, the notebook narrows the final deep dive to Florida surfing incidents. It compares season and time-of-day patterns for that subset to support more specific recommendations.

## Main Direction

The project explores the idea that location may be a stronger risk factor than activity alone. Based on the analysis, the notebook zooms into the United States, then state-level patterns, and finally Florida surfing activity. This supports recommendations around where to operate, when to operate, and how to communicate risk responsibly.

## Presentation

The presentation slides are linked in `presentation_slides.txt`.
