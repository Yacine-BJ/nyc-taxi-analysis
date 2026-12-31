# NYC Taxi Analysis

<img src="docs/assets/banner.svg" alt="NYC Taxi Analysis: trip records checked, cleaned and analysed with PySpark" width="100%">

A PySpark notebook that explores New York yellow taxi trips from January 2025, finds the records that can't be real, and keeps 3.29 million clean trips for analysis.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture-dark.svg">
  <img src="docs/assets/architecture-light.svg" alt="Trip records are explored, inspected and filtered into a clean dataset" width="100%">
</picture>

- **Explore:** measures revenue by vendor, weekday and zone, then revenue per mile and per minute.
- **Inspect:** follows up odd results, using window functions to find the longest and shortest trip of each vendor.
- **Filter:** adds trip duration and average speed, then removes the trips that break one of the rules below.

## What was wrong in the data

| Problem | Example from the notebook |
|---|---|
| Trips that end before they start | A duration of about -36 days |
| Trips that last for days | 94 hours for 6.55 miles |
| Impossible speeds | 18.78 miles in one second |
| Negative or zero totals | A total of -$36.45 |
| Missing durations | Every trip from vendor 7 |

## Cleaning rules

| Field | Kept |
|---|---|
| Total amount | Above $0 |
| Duration | 1 minute to 4 hours |
| Distance | Above 0 miles |
| Average speed | 2 to 100 mph |

3,294,938 trips pass every rule. The fastest one left averages 99.4 mph.

## Quick start

You need Jupyter with PySpark.

1. Download the January 2025 yellow taxi file from the [TLC trip record page](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page).
2. In `analysis.ipynb`, change the path in `spark.read.parquet(...)` to your copy.
3. Run all the cells.

## Project layout

```text
analysis.ipynb   exploration, checks and cleaning
docs/assets/     images for this page
```

## Limits

- The revenue figures in the notebook were calculated before cleaning. They haven't been recalculated on the clean trips.
- The notebook covers one month of data.
