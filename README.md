# US Road Accident Analysis using PySpark

## Problem statement
Use Apache Spark (PySpark) to read a large real-world CSV dataset, check its quality, clean and transform it, and store the result in Parquet format.

## Dataset
| Item | Value |
|---|---|
| Name | US Accidents (2016-2023) |
| Source | https://huggingface.co/datasets/ch1khang/us-accidents-2016-2023 |
| File | US_Accidents_March23.csv |
| Original size | 2.85 GB |
| Records | 7,728,394 |
| Columns | 46 |

It describes road accidents in the United States: severity, location, time, weather and nearby road features. Important columns are ID, Severity, Start_Time, End_Time, Start_Lat, Start_Lng, City, State, Distance(mi), Temperature(F), Visibility(mi) and Weather_Condition. The dataset itself is not included in this repository.

**Environment:** Google Colab, PySpark 4.2.1, local mode.

## How to run
Open the notebook in Google Colab and choose **Runtime > Run all**. The notebook downloads the dataset itself.

## Steps performed
1. Created a Spark session and downloaded the dataset.
2. Read the CSV with a custom schema (`StructType`).
3. Checked for corrupted records.
4. Explored the data: columns, schema, sample rows and statistics.
5. Checked null, invalid and duplicate values.
6. Handled nulls and applied transformations.
7. Validated the final data, wrote it to Parquet and read it back.

## Schema and reading options
- **Schema:** Severity is an integer, measurements are doubles, road features are booleans and text fields are strings. Zipcode stays a string because it is an identifier and can contain hyphens.
- **Timestamps:** read as strings, then converted with `to_timestamp`.
- **Options:** header row, comma delimiter, and `quote`/`escape` for descriptions containing commas or quotes.
- **Parsing mode:** `PERMISSIVE`, so bad rows are kept for inspection instead of being dropped (`DROPMALFORMED`) or stopping the job (`FAILFAST`).
- **Corrupted records:** none were found (count = 0).

## Data quality findings
| Column(s) | Null values | Share |
|---|---|---|
| End_Lat, End_Lng | 3,402,762 | 44.0% |
| Precipitation(in) | 2,203,586 | 28.5% |
| Wind_Chill(F) | 1,999,019 | 25.9% |
| Wind_Speed(mph) | 571,233 | 7.4% |
| Visibility(mi) | 177,098 | 2.3% |
| Weather_Condition | 173,459 | 2.2% |
| Temperature(F) | 163,853 | 2.1% |

- No severity values outside 1-4, no humidity outside 0-100, and no end time before start time.
- 22 records have a temperature above 140 F (maximum 207 F), which is likely a recording error. They were identified but kept unchanged.

## Null handling
| Columns | Strategy | Reason |
|---|---|---|
| Temperature, Humidity, Pressure, Visibility, Wind speed | Median | Keeps every row and is not pulled by extreme values |
| Wind_Chill | Temperature, then median | The two are closely related |
| Precipitation | 0, with a `Precipitation_Missing` flag | Assumes unrecorded means none, and keeps track of it |
| Text columns | "Unknown" | The value cannot be guessed |
| End_Lat, End_Lng, Weather_Timestamp | Left null | Inventing places or times would be wrong |

## Duplicate removal
`dropDuplicates(["ID"])` was applied. There were 7,728,394 records before and after, so no duplicate IDs exist.

## Transformations
| Transformation | Purpose |
|---|---|
| Accident_Duration_Minutes | Measure how long traffic was affected |
| Accident_Year, Month, Hour | Analyse trends over time |
| Severity_Category | Readable severity labels |
| Rush_Hour | Compare peak and off-peak accidents |
| Time_Period | Morning, afternoon, evening and night patterns |
| Distance_Category | Group by length of road affected |
| Temperature_Category | Cold, moderate and hot conditions |
| Weather_Category | Reduce many weather descriptions to a few groups |
| trim and upper on City and State | Consistent location text |
| Dropped Turning_Loop and Country | Each has only one value |
| Renamed Distance(mi) and Temperature(F) | Simpler column names |
| groupBy with a window function | Rank the top three cities in each state |

## Final validation and Parquet output
| Measure | Original | Final |
|---|---|---|
| Records | 7,728,394 | 7,728,394 |
| Columns | 46 | 55 |
| Duplicate IDs | 0 | 0 |
| Size on disk | 2.9 GB (CSV) | 888 MB (Parquet) |

The data was written with `overwrite` mode as 64 part files with a `_SUCCESS` marker, then read back with the same record count (7,728,394) and 55 columns.

![Parquet output](parquet_output.png)

## Why Parquet instead of CSV
- Columnar storage lets a query read only the columns it needs.
- The schema is stored with the data.
- Compression makes it much smaller, here less than a third of the CSV size even with extra columns.
- Column statistics let Spark skip data that cannot match a filter.

## Challenges and solutions
- **Parquet writing failed on local Windows** because of the Hadoop `winutils` dependency. The project was moved to Google Colab.
- **Repeated recomputation made validation slow** because Spark evaluates lazily. The cleaned DataFrame was cached.

## Conclusion
PySpark processed about 7.73 million records, handled missing values without losing any rows, added analysis-ready columns and stored the result in a much smaller Parquet dataset.
