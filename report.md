# Next-Hour Chicago Beach Air Temperature Forecast

## Executive Summary

[Which forecast had lower test MAE, and by how many degrees Celsius? Identify the model, stations and period your answer covers.]

Linear regression forecast achieved a lower test MAE, about 0.008 degrees Celsius lower than Ridge (alpha = 1000) and about 0.022 degrees Celsius lower than Random Forest for air temperature. Forecasts covered the Foster and Oak Street weather stations. For training and validation, a sample covering a target time period of 01/01/2022 00:00:00 to 06/30/2024 23:00:00 Chicago time. For testing, a target time period of 07/01/2024 00:00:00 to 01/01/2025 00:00:00 Chicago time.

## Data and Cleaning

[Summarize the audit and station coverage. What evidence shows that cleaning preserved usable readings and distinguished them from gaps?]

Based on q1_station_coverage, coverage was fairly even for the Foster and Oak Street stations. Among the 26,304 expected hours for each station, 25,407 hours were observed for Foster Weather Station (96.59% of Foster expected hours) and 25,482 hours were observed for Oak Street Weather Station (96.88% of Oak Street expected hours). The audit covers dates from 01/01/2022 00:00:00 to 12/31/2023 23:00:00 in Chicago time for both stations. 

The preservation of usable readings is evidenced by the number of rejected rows (6, q2_cleaning_audit) and cleaned rows (50,889, q2_cleaned_observations) equaling the release total (50,895, q1_release_audit). This check ensures that only observed rows not meeting the quality checks (e.g. no UTC instant) were removed from the "weather" dataset, the remaining, eligible rows were kept, and no rows from the release went missing or duplicated. Preserved rows were distinguished from gaps as the release rows were checked for whether they contained a unique station_name, measurement_timestamp_utc pair where both values are present/not null. The presence of both values indicated the station observed a local timestamp with a UTC instant rather than an unmeasured gap. The number of preserved rows (50,889, q2_cleaned_observations) shows the number of rows that passed this pair requirement.

![Release exploration](output/q1_visualizations.png)

## Patterns

[Report a training pattern with numbers from Q5. What does one correlation tell you, and what remains uncertain?]
Training air temperatures were highest across both Foster and Oak Street stations in July-August, averaging 22-24 °C in both months. Training air temperatures were lowest in December-January, averaging -4 to -5 °C in 2022 and 0 to 1°C in 2023. Across both stations, air temperatures were generally highest (yellow) in 15:00-16:00 Chicago time and lowest in 6:00-8:00 Chicago time.

![Training patterns](output/q5_patterns.png)

## Forecast Design

[Describe what each forecast could use at the cutoff. How did your split and preprocessing keep future information out of the comparison?]

## Model Results

[Replace the table with the four rows from Q9. Delete this prompt.]

| Evaluation set | Model | MAE | RMSE | R2 | n |
|---|---|---:|---:|---:|---:|
| Validation | persistence_baseline | 0.617 | 1.037 | 0.989 | 8293 |
| Validation | linear_regression | 1.229 | 3.162 | 0.897 | 8293 |
| Test | persistence_baseline | 0.507 | 0.780 | 0.993 | 8280 |
| Test | linear_regression | 0.793 | 1.757 | 0.966 | 8280 |

[Compare the forecasts on validation and test using your numbers. Where does the overall test result hold across stations and months?]

Test forecasts for air temperature were generally more accurate from Oak Street Weather Station, generating an R2 of 0.9715 compared to Foster's 0.9608 and a MAE of 0.74 compared to Foster's 0.84.

![Final model results](output/q8_final_visualizations.png)

## Limitations

[Give a specific limitation of the data or evaluation. How does it narrow your conclusion?]
