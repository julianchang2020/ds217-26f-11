# Next-Hour Chicago Beach Air Temperature Forecast

## Executive Summary
This project evaluated the accuracy of three models - linear regression, Ridge (alpha = 1000), and Random Forest - in forecasting air temperatures in Chicago Beach. While linear regression forecast was the strongest candidate of the three models (lowest validation MAE, lowest RMSE, and highest R2), persistence still generated more accurate results with an lower test MAE of 0.507 degrees Celsius for air temperature (q7_validation_metrics). Persistence's test MAE was 0.287 degrees Celsius lower than linear regression's MAE of 0.793. Weather measurements and forecasts came from two weather stations - Foster and Oak Street. Training and validation results covered a target time period of 01/01/2022 00:00:00 to 06/30/2024 23:00:00 Chicago time for both stations (q6_split_summary). Furthermore, testing results covered a target time period of 07/01/2024 00:00:00 to 01/01/2025 00:00:00 Chicago time (q6_split_summary).

## Data and Cleaning
Based on q1_station_coverage, coverage was similar for the Foster and Oak Street stations. Among the 
26,304 expected hours for each station, 25,407 hours were observed by Foster Weather Station (96.59% of Foster's expected hours, q1_station_coverage) and 25,482 hours were observed by Oak Street Weather Station (96.88% of Oak Street's expected hours, q1_station_coverage). The audit covers dates from 2022-01-01 00:00:00 to 2024-12-31 23:00:00 Chicago time for both stations (q1_station_coverage). 

The preservation of usable readings is evidenced by the number of rejected rows (6, q2_cleaning_audit) and cleaned rows (50,889, q2_cleaned_observations) equaling the release total (50,895, q1_release_audit). This check ensures that Q2's data cleaning only removed observed rows with invalid keys (e.g. no UTC instant), the remaining, eligible rows were kept, and no rows from the release went missing or duplicated. This check also ensures that existing gaps were left preserved, with no additional rows or placeholders being added to the cleaned data for skipped hours.

In Q2, preserved rows were distinguished from gaps by checking if they contained a unique station_name, measurement_timestamp_utc pair where both values were not null, NA, or NaT. The presence of a release station and UTC datetime indicated that a local timestamp with a single UTC instant was recorded by a station, meaning a valid weather record was present. All 50,889 preserved rows passed this check and were kept (q2_cleaned_observations). These rows differed from gaps which included hours that were not recorded and did not have any rows corresponding to them in the release dataset. No action was taken on these gaps, causing the cleaned and rejected row counts to stay at 50,889 and 6 respectively.

For Q2's data cleaning step, "station_name" and "measurement_timestamp_utc" were treated as composite keys as they together served as a unique identifier for a weather entry. Rows with missing readings (NA for numerical parameters such as air temperature and relative humidity) still had a complete station_name, measurement_timestamp_utc pair indicating a valid timestamp and weather entry was logged for a station. Because they still recorded a release station and UTC instant (a complete identifier), rows with missing readings remained valid and were preserved in Q2 unless they were duplicates. On the other hand, hours without a station record did not have a complete station_name, measurement_timestamp_utc pair as station_name was NA, indicating the timestamp was not observed by a station or the station was unknown. Because they didn't contain a release station, these rows had invalid keys and were removed during cleaning through the pair check in Q2.

![Release exploration](output/q1_visualizations.png)

## Patterns
Training covered target dates from 2022-01-01 00:00:00 to 2023-12-31 23:00:00 Chicago time. Among the training data, air temperatures were highest across both Foster and Oak Street stations in July-August, averaging 22-24 °C in both months. Training air temperatures were lowest in December-January, averaging -4 to -5 °C in 2022 and 0 to 1°C in 2023. Across both stations, air temperatures were generally highest (yellow) in 15:00-16:00 Chicago time and lowest in 6:00-8:00 Chicago time as indicated in q5_patterns below.

A positive correlation was observed between air temperature and solar radiation (corr = 0.27, q5_correlations). This relationship indicates that an increase in solar radiation is associated with an increase in air temperature assuming other predictors are kept constant. However, this association alone is not able to accurately predict future air temperatures as other variables such as wind speed (corr = -0.178, q5_correlations) and barometric pressure (corr = -0.224, q5_correlations) frequently change and may also influence the forecast (earlier assumption may not hold).

![Training patterns](output/q5_patterns.png)

## Forecast Design
The persistence model utilizes each row's current air temperature reading only. The linear regression model also utilizes current air temperatures as well as the other feature columns including relative humidity and interval rain. The q4_features data was split into train, validate, and test datasets; training uses target timestamps from 2022-01-01 to 2023-12-31 Chicago time, validation incorporates 2024-01-01 to 2024-06-30 Chicago time, and test target dates range from 2024-07-01 to 2025-01-01 Chicago time (q6_split_summary). The split and preprocessing process keeps future information out of the comparison by restricting the pipeline scope to training and validation information only. SimpleImputers and StandardScalers are wrapped in the pipeline and calculate medians/most frequent values using existing training and validation information within a specific time range, leaving the subsequent, future test data out. 

## Model Results

| Evaluation set | Model | MAE | RMSE | R2 | n |
|---|---|---:|---:|---:|---:|
| Validation | persistence_baseline | 0.617 | 1.037 | 0.989 | 8293 |
| Validation | linear_regression | 1.229 | 3.162 | 0.897 | 8293 |
| Test | persistence_baseline | 0.507 | 0.780 | 0.993 | 8280 |
| Test | linear_regression | 0.793 | 1.757 | 0.966 | 8280 |

As illustrated in the table above, persistence beat my selected model, linear regression, and achieved more accruate forecasts for air temperature overall. Persistence generated a validation R2 of 0.989 and validation MAE of 0.617 compared to linear regression's 0.897 and 1.229 respectively. For test rows, persistence predictions also had less error, with a test R2 of 0.993 and test MAE of 0.507 compared to linear regression's 0.966 and 0.793 respectively. A similar trend was also observed in q8_station_metrics for Foster and Oak Street Weather stations, where persistence generated less mean absolute error and higher R2 values. 

Predictions made by the persistence and linear regression models were similar across the spring, summer, and fall months. q8_final_visualizations below indicated that the MAEs for linear regression were slightly lower than persistence from March to October. However, persistence outperformed linear regression as it generated less error from November to February. Overall, the test result and linear regression model holds well between the months of March to October, but deviates the most between November and February (around the winter months).

![Final model results](output/q8_final_visualizations.png)

## Limitations
Based on the data generated in Q8 and q8_final_visualizations, linear regression accurately forecasts air temperature between March and October, generating lower mean absolute errors than persistence during these months for validation and test data. However, the model performs poorly around the winter months between November and February, with higher errors and deviations from persistence observed during this period. Upon further investigation, many rows with December and January timestamps generated zeros for model predictions. This finding suggests that imputation method may have contributed to inaccurate model predictions during December and January timestamps and increased the model's mean absolute errors.


