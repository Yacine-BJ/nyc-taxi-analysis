Project Overview

This section focuses on understanding the NYC taxi trip dataset using PySpark. The dataset contains millions of records, including operational ride information and financial data. The EDA was designed to uncover anomalies, assess data quality, and compute high-level insights for subsequent KPI calculations.

1. Data Exploration

Schema inspection: Verified all column types (timestamps, numerical, categorical) and identified missing or null values.

Data completeness: Checked for missing or null values in key columns such as pickup_datetime, dropoff_datetime, trip_distance, and total_amount.

Basic descriptive statistics:

trip_distance: min, max, average

trip_duration_seconds: min, max, mean

total_amount and fare_amount: distribution and anomalies

2. Anomaly Detection

During EDA, several inconsistencies were observed:

Negative and zero total_amount

Indicative of refunds, cancellations, or ledger adjustments.

Not operational trips; excluded from operational KPIs.

Invalid or extreme trip durations

Negative durations and trips lasting multiple days were detected.

Physical impossibilities highlighted the need for duration filtering.

Unrealistic trips

1-second trips with long distances or unusually high fares.

Revealed data recording issues, system clock misalignment, or post-processing artifacts.

Physical inconsistencies

Average speed calculations revealed impossible values (> 60,000 mph).

Used as a criterion for filtering out corrupted trips.

Duplicate or conflicting records

Multiple rows with the same pickup timestamp but opposite financial totals, confirming financial adjustments.

3. Data Cleaning Insights

Created derived columns:

trip_duration_seconds = dropoff_timestamp - pickup_timestamp

avg_speed_mph = trip_distance / (trip_duration_seconds / 3600)

Defined filtering rules to prepare a KPI-ready dataset:

Remove negative or zero fares (total_amount > 0)

Keep realistic trip durations (60 ≤ trip_duration_seconds ≤ 14400)

Remove trips with zero or negative distance (trip_distance > 0)

Filter out unrealistic average speeds (2 ≤ avg_speed_mph ≤ 100)

4. Key Observations

Data contains a mixture of operational rides and financial adjustment records.

Many anomalies are systematic, such as refunds and ledger corrections.

A domain-driven cleaning approach is required before calculating KPIs like:

Revenue per vendor

Revenue per mile / minute

Trip efficiency metrics
