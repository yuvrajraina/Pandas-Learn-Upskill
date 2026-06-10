# Airbnb Data Cleaning Pipeline

This repository contains a Pandas portfolio project based on the Kaggle Learn Pandas workflow. The project shows how to turn raw Airbnb listings into clean, analysis-ready data with repeatable cleaning rules, validation checks, summary tables, and exportable artifacts.

## Files

- `kaggle_pandas_to_production_airbnb_cleaning_pipeline.ipynb` - Full executable Kaggle-style notebook with the complete Airbnb cleaning pipeline.
- `airbnb_cleaning_comments_only_build_guide.ipynb` - Comments-only companion notebook. It contains planning notes and TODO comments for rebuilding the project without including solution code.
- `README.md` - GitHub overview and usage notes.

## Dataset

Recommended dataset:

New York City Airbnb Open Data from Kaggle, usually available as `AB_NYC_2019.csv`.

When running on Kaggle, attach the dataset to the notebook. The executable notebook is designed to search the Kaggle input directory for a CSV with the expected Airbnb listing columns. If no dataset is attached, it can use a small generated sample so the notebook structure still runs.

## Project Workflow

The full cleaning notebook is organized around these steps:

1. Load and inspect raw Airbnb listing data.
2. Standardize column names and expected schema.
3. Measure missing values, duplicates, and suspicious ranges.
4. Apply documented cleaning rules for prices, dates, reviews, coordinates, and availability.
5. Deduplicate listings by listing id.
6. Engineer analysis-friendly features such as price buckets, active listing flags, host scale segments, and potential annual revenue.
7. Validate the cleaned dataset with pass/fail checks.
8. Create stakeholder-ready summary tables and simple visual checks.
9. Export cleaned data, quality reports, and cleaning documentation.
10. Write portfolio-ready project summary bullets.

## Expected Outputs

The executable notebook can produce outputs such as:

- `clean_airbnb_listings.csv`
- `neighbourhood_room_summary.csv`
- `top_neighbourhoods.csv`
- `quality_report.json`
- `cleaning_decisions.md`

## Skills Demonstrated

- Pandas data cleaning
- Missing-value analysis
- Schema standardization
- Data validation
- Feature engineering
- Reusable pipeline design
- Exporting clean analytics artifacts
- Portfolio-ready technical communication

## How to Use

Open `kaggle_pandas_to_production_airbnb_cleaning_pipeline.ipynb` when you want to run the full project.

Open `airbnb_cleaning_comments_only_build_guide.ipynb` when you want a no-code planning scaffold. That notebook is useful for practice, teaching, or rebuilding the pipeline from scratch because it contains only comments and instructions.

## Next Steps

- Add unit tests for the cleaning helper functions.
- Convert the pipeline into a Python module.
- Schedule the cleaning job with GitHub Actions, Airflow, or Dagster.
- Load the cleaned outputs into a SQL warehouse.
- Build a price prediction model using the cleaned features.
