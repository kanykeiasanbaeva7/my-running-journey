# My Running Journey
### Training, Performance & Injury Analysis

## Project Overview

In this project, I used Microsoft Excel to analyse 96 of my running records from July to December 2023.

I wanted to understand how my running performance improved and how my training changed before and during injury.

I cleaned, checked and analysed the data, then created a dashboard to present my main findings.

[Download the Excel workbook](My_Running_Journey.xlsx)

## The Story Behind This Project

In October 2022, I came across Ironman Cascais by chance. I watched tired athletes keep going until they reached the finish line. When I heard the words “You are an Ironman,” I thought to myself, “I want to hear those words too, one day.”

A triathlon was not something I could afford at the time, so I decided to start with running.

In 2023, I signed up for the Lisbon Half Marathon because I wanted to run across the 25 de Abril Bridge. I had only crossed it by car before. I wasn't sure if I could finish in under two hours, but I decided to try. And I did.

That experience changed the way I saw myself. I realised I was capable of more than I thought. I wanted to improve, run faster and challenge myself further.

In July, I started training with a coach and following a training plan.

When I started learning data analytics, I decided to use my own running data to understand my progress, training habits and challenges.

For me, this project brings together my love for running and my journey into data analytics.

## Project Objectives

Through this project, I wanted to answer five main questions:

- How did my weekly running distance change over time?
- How did my training habits change before and during injury?
- Did I become a more efficient runner, or was I simply running harder?
- How did my pace change over 5K and 10K distances?
- How was my running distance divided across different types of training?

## Dataset

The dataset is based on my personal running records from TrainingPeaks, which I manually collected and organised in Excel.

| Dataset Overview | Value |
|---|---|
| Data source | TrainingPeaks |
| Data collection method | Manual data entry |
| Period | July to December 2023 |
| Training records | 96 |
| Training weeks | 26 |
| Active days | 91 |
| Total distance (cleaned data) | 608.4 km |
| Workout types (cleaned data) | 17 |
| Races | 3 |

### Data Dictionary

| Cleaned column | Meaning / unit |
|---|---|
| Date | Date of the training record |
| Training Week | Training week label (e.g. 2023-W27) |
| Workout type | Standardised type of workout |
| Distance (km) | Recorded distance in kilometres |
| Duration (sec) | Recorded duration in seconds |
| Pace (sec/km) | Recorded average pace in seconds per kilometre |
| Avg HR (bpm) | Average heart rate in beats per minute |
| Max HR (bpm) | Maximum heart rate in beats per minute |
| Injury Status (Yes = injured) | Recorded injury status |
| Goal achieved? | Yes or No for the three races; blank for other workouts |

Training weeks run from Sunday to Saturday. Some days contain more than one training record. In Raw Data, Duration (min) uses the source format mm.ss (for example, 45.10 means 45 minutes and 10 seconds, not 45.10 decimal minutes). Power Query converts this format to seconds. The original motivational notes are kept in Raw Data but are not used in the analysis.

## Tools & Skills

**Tools:**
- Microsoft Excel
- Power Query
- PivotTables
- Excel Data Model
- TrainingPeaks (data source)

**Skills applied:**
- Data collection and organisation
- Data cleaning and transformation
- Data validation
- Exploratory Data Analysis (EDA)
- Excel formulas and calculations
- Data visualisation
- Dashboard design
- Data storytelling

## Data Cleaning & Validation

Since the data was collected manually, I needed to check its accuracy before starting the analysis.

I used Power Query to clean and prepare the data:

- Standardised workout names and corrected inconsistent formatting.
- Converted running duration into seconds and pace into seconds per kilometre.
- Set the correct data types for each column.
- Kept the original data separate from the cleaned dataset.

### Data Validation

To check the accuracy of the running data, I compared the recorded pace with the pace calculated from duration and distance.

**Calculated pace = Duration (seconds) / Distance (km)**

I investigated records with larger differences by comparing them with the original TrainingPeaks data.

This helped me identify and correct eight incorrect values across six training records, including distance, duration, pace and heart rate.

After these corrections, all 96 records had a pace difference of less than 2 seconds per kilometre. I used 2 seconds as a practical validation threshold for this dataset, not as a universal standard.

I also added a Data Validation Summary to the Analysis sheet to show the results of the checks.

| Validation check | Result |
|---|---:|
| Raw and cleaned records | 96 each |
| Exact duplicate rows in Clean Data | 0 |
| Records above 2 sec/km before correction | 6 |
| Records above 2 sec/km after correction | 0 |
| Corrected records / values | 6 / 8 |
| Maximum pace deviation before correction | 6.91 sec/km |
| Maximum pace deviation after correction | 1.55 sec/km |
| Missing values in the nine core columns | 0 |
| Missing goal values for race records | 0 |

The original correction results are historical values; the current row count, duplicates, pace differences and missing values are checked with Excel formulas. The 93 blank values in the race goal field were retained because the field was not applicable to non-race workouts.

## Data Analysis

After cleaning and checking the data, I used PivotTables, the Excel Data Model and Excel formulas to analyse my running performance.

The analysis focused on five areas:

- **Weekly training volume:** Used a 4-week rolling average to identify changes in weekly running distance.
- **Training and injury:** Compared four weeks before the first recorded injury (W40–W43) with the first four full weeks during the injury period (W45–W48). I used two periods of equal length and excluded W44 because it contained both injured and non-injured records.
- **Running efficiency:** Compared the first and last eight-week periods before injury (W27–W34 and W36–W43), using only records classified as Easy Run to keep the workout type consistent. W35 falls between the two equal-length periods. I also compared runs within 135–145 bpm, a range that contains both period mean heart rates. This was an exploratory comparison range, not a physiological threshold.
- **Running performance:** Compared earlier and later running pace over 5K and 10K distance categories.
- **Training distribution:** Grouped 17 workout types into five training categories. I used SUMIF to calculate distance by workout name directly from the cleaned table, rather than relying on PivotTable row positions.

I also calculated my race goal achievement rate using the three recorded race goals. Goal achievement is based on my original Yes/No entries, not a time target calculated in Excel. The specific target times are not stored in the dataset.

### Sensitivity Analysis

I checked whether the choice of weeks or heart rate range affected the results. Including W35 in either of two alternative eight-week comparisons still showed a faster overall easy-run pace in the later period.

I also tested three overlapping heart rate ranges using the original comparison periods (W27–W34 and W36–W43). Pace is the arithmetic mean of the recorded pace per run, so each run has the same weight.

| HR range (bpm) | Earlier runs | Later runs | Earlier pace | Later pace | Pace change |
|---|---:|---:|---:|---:|---:|
| 130–140 | 10 | 3 | 7:25 | 6:45 | -9.1% |
| 135–145 | 10 | 5 | 6:41 | 6:41 | +0.1% |
| 140–150 | 9 | 8 | 6:36 | 6:29 | -1.8% |

Pace is shown in min/km. The percentage changes use unrounded averages. The results depend on the heart rate range, and some groups have very few runs. This is an exploratory comparison, not proof of a change in running efficiency.

## Dashboard

I created an Excel dashboard to present the main findings of my analysis in one place.

The dashboard includes four key indicators (KPIs):

- Total distance: 608.4 km
- Active days: 91
- Total running time: 64.1 hours
- Race goals achieved: 2 out of 3

It also includes five charts showing training volume, changes in training during injury, easy run pace and heart rate, running performance and training distance distribution.

![My Running Journey dashboard](Dashboard.png)

## Key Findings

### 1. Training Volume Before Injury

My average weekly running distance increased by 18.2%, from 28.13 km (W36–W39) to 33.25 km (W40–W43), before my first recorded injury.

### 2. Changes in Training During Injury

During the four-week injury comparison period, my average weekly distance decreased by 56.6% compared with the four weeks before injury.

The number of active days per week fell by 47.1% (4.25 to 2.25), while distance per active day decreased by 18.0% (7.82 to 6.42 km). This shows that I ran less often and covered shorter distances when I did run.

### 3. Running Efficiency

My average easy run pace improved from 7:03 to 6:27 min/km, but my average heart rate increased from 138 to 145 bpm.

When I compared easy runs within the same heart rate range (135–145 bpm), my average pace stayed almost the same at 6:41 min/km.

The sensitivity analysis showed different results across heart rate ranges. Running faster did not necessarily mean I had become more efficient, but I cannot conclude that my efficiency stayed the same either.

### 4. Running Performance

My pace improved in both distance categories:

- 5K (test to race): from 5:13 to 4:27 min/km (14.7% reduction in average pace).
- 10K (race to race): from 5:07 to 4:52 min/km (4.9% reduction in average pace).

I also achieved two out of my three race goals.

### 5. Training Distribution

Easy and endurance runs made up 60.9% of my total distance, while quality sessions made up 26.6%.

I ran more than twice as far in easy and endurance runs as in quality sessions.

## Limitations

- The dataset covers only six months of training and reflects my personal experience.
- The data was collected manually, so some errors may still remain.
- The comparison of easy runs within the 135–145 bpm range was based on a small number of runs (10 vs 5). The other heart rate ranges overlap and also have small samples. The results are exploratory.
- Factors such as weather, running routes, elevation and recovery were not included in the analysis.
- The 5K comparison is based on a training test and a race, not two identical events. Recorded distances also differ slightly within each race distance category.
- Training categories were based on workout types rather than actual time spent in different heart rate zones. New workout types would need to be assigned to a category.
- The workbook is designed for this historical dataset. Some comparison periods and dashboard conclusions are fixed, rather than automatically adapting to new data.
- The analysis shows changes in training before and during injury, but does not prove what caused the injury.

## Conclusion

This project gave me a better understanding of how my running performance and training habits changed over six months.

The analysis showed improvements in my 5K and 10K pace, changes in training volume before and during injury, and the importance of considering heart rate when evaluating running performance.

From a data analytics perspective, this project helped me develop practical skills in data cleaning, validation, analysis and visualisation. It also taught me the importance of questioning initial assumptions and drawing conclusions based on evidence.

By working with real personal data, I was able to turn raw training records into meaningful insights and present them through a clear Excel dashboard.
