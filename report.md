# Next-Hour Chicago Beach Air Temperature Forecast

## Executive Summary

[Which forecast had lower test MAE, and by how many degrees Celsius? Identify the model, stations and period your answer covers.]

Linear regression forecast achieved a lower test MAE, about 0.008 degrees Celsius lower than Ridge (alpha = 1000) and about 0.022 degrees Celsius lower than Random Forest for air temperature. Forecasts covered the Foster and Oak Street weather stations. For training and validation, a sample covering a target time period of 01/01/2022 00:00:00 to 06/30/2024 23:00:00 Chicago time. For testing, a target time period of 07/01/2024 00:00:00 to 01/01/2025 00:00:00 Chicago time.

## Data and Cleaning

[Summarize the audit and station coverage. What evidence shows that cleaning preserved usable readings and distinguished them from gaps?]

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
