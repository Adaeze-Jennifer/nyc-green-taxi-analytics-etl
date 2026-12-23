# NYC Green Taxi Analytics: SQL Case Study (2017–2020)📊
An end-to-end SQL project on four years of NYC Green Taxi data, from auditing the raw tables and isolating corrupted rideshare records to answering 10 business questions on pricing, operations, geography and market decline.

![Summary](images/00_nyc_taxi_summary.png)

## 📌 Highlights
- **Data integrity:** successfully audited millions of rows and removed 942,199 app-based rideshare records (414,107 in 2019, 528,092 in 2020) that had leaked into the green taxi tables and would have distorted every metric.
- **Best-paying hours:** trips starting at **5-6 AM** had the highest average total fare in every year (about $21 in 2018-2020).
- **Traffic bottleneck:** the slowest common route was **Red Hook to Downtown Brooklyn** (Zone 52 to 65) at 7.17 MPH over 6,630 trips.
- **Market decline:** traditional green taxi trips fell **89.7%,** from 11.74M (2017) to 1.21M (2020).

## 🛠️ Tech Stack
- **Database Engine:** Microsoft SQL Server (SSMS)
- **Advanced SQL Core:** CTEs, Window Functions ```(DENSE_RANK, PERCENTILE_CONT)```, Conditional Aggregations, Joins and ```UNION ALL```.

## ❓Business Questions

|        **Theme**        |                                                                                    **Questions**                                                                                    |
|:-----------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Pricing and revenue** | Which hour has the highest average fare? Do short trips <br>get higher tip percentages? How do cash and card revenue compare?                                                       |
| **Operations**          | How many zero-passenger trips still charged a fare? Do larger<br>groups travel further or pay more? How far did trip volume and <br>revenue fall between April 2019 and April 2020? |
| **Geography**           | Which pickup zones are busiest? Which routes have the lowest average speed?                                                                                                         |
| **Macro trends**        | How did trip volume change year over year after cleaning? Are the <br>longest trips more likely to use standard or negotiated rates?                                                |                                                                                     |

**Full queries:** [`SQL Queries`](https://github.com/Adaeze-Jennifer/nyc-green-taxi-analytics-etl/tree/main/SQL_Queries)

## 📚Dataset
* **Source:** NYC Taxi and Limousine Commission (TLC) Green Taxi trip records. Add the download link here.
* **Period:** 2017 to 2020, loaded into SQL Server as one table per year (for example, 2019_taxi_trips).
* **Granularity:** one row per taxi trip. After cleaning, the four years hold about 27.4 million trips.
**Key fields used:**
- **Time:** lpep_pickup_datetime, lpep_dropoff_datetime
- **Location:** PULocationID, DOLocationID (TLC taxi zones)
- **Trip:** passenger_count, trip_distance
- **Money:** fare, tip and total amount
- **Codes:** VendorID, RatecodeID, payment_type
  
_Known data issue: 2019 and 2020 contain rows with NULLs in the code and passenger fields, caused by rideshare records mixed into the data (see Phase 1)._

_Meanings of the codes are in DATA_DICTIONARY.md._

## Phase 1: Data audit and cleaning
The audit found that **414,107 rows (2019)** and **528,092 rows (2020)** had NULLs across ```VendorID```, ```passenger_count```, ```RatecodeID``` and ```payment_type```.

**Likely cause:** around 2019, app-based high-volume for-hire records (Uber/Lyft-style trips) appeared in the green taxi schema. They have no in-cab meter data, so the telemetry columns are empty.

**Decision:** filling the gaps (for example, assuming 1 passenger) would have added nearly 1 million rides that are not traditional taxi trips. Instead, I separated them out:

```
--Pipeline Segregation: Isolating traditional taxi telemetry from rideshare data
SELECT * 
INTO dbo.2019_Taxi_Trips_Cleaned 
FROM dbo.[2019_taxi_trips]
WHERE VendorID IS NOT NULL; -- Excludes the 414,107 incomplete rideshare entries
```
## Phase 2:📈 Key Analytical findings
|   | **Finding**                          | **Result**                                                                                                               |
|:-:|--------------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| 1 | **Highest-value hours**              | 5-6 AM ranked top 2 in every year. Average fare in 2019: $21.80 at 6 AM, $20.33 at 5 AM.                                 |
| 2 | **Cash vs card**                     | Cash trips averaged slightly more than card trips every year (2017: $14.33 vs $14.01).                                   |
| 3 | **Zero-passenger trips with a fare** | Rose from 1,754 (2017) to 12,278 (2018), worth $189,969.83 in 2018.                                                      |
| 4 | **Congestion**                       | Worst corridor: Zone 52 to 65 at 7.17 MPH. Several short Downtown Brooklyn routes sit near 7.5 MPH.                      |
| 5 | **Market contraction**               | 11.74M, 8.81M, 5.63M and 1.21M trips from 2017 to 2020, a drop of 89.7%. April 2020 volume fell 95.2% on April 2019. |

<details>
  <summary><strong>See the detail behind findings 1-5</strong></summary>
  <br>

### 1. High-value Hours
**Objective:** Find the top 3 most profitable hours of the day per year based on average ticket size.
Hours were ranked per year with ```DENSE_RANK() OVER (PARTITION BY Data_Year ORDER BY Avg_Total_Amount DESC)```.

| **#** | **Year** | **Rank 1 (hour, avg fare)** |  **Rank 2**  |  **Rank 3**  |
|:-----:|:--------:|:---------------------------:|:------------:|:------------:|
| 1     | 2017     | 5 AM, $17.41                | 6 AM, $16.94 | 4 AM, $15.52 |
| 2     | 2018     | 6 AM, $21.06                | 5 AM, $20.19 | 7 AM, $18.37 |
| 3     | 2019     | 6 AM, $21.80                | 5 AM, $20.33 | 7 AM, $18.28 |
| 4     | 2020     | 5 AM, $21.17                | 6 AM, $20.98 | 4 AM, $17.06 |

**Insight:** **5:00 AM and 6:00 AM** consistently ranked as the most profitable hours per trip across all four years, capturing high-fare long-distance airport runs and early worker commutes before morning gridlock sets in.

### 2. Cash vs card
**Objective:** Profile total revenue generation across distinct consumer payment categories.

| Year |    Method   |  Trips  | Avg fare | Avg tip | Avg total |
|:----:|:-----------:|:-------:|:--------:|:-------:|:---------:|
| 2017 | Cash        | 253,696 | $11.78   | $1.20   | $14.33    |
| 2017 | Credit card | 348,539 | $11.48   | $1.18   | $14.01    |
| 2019 | Cash        | 72,347  | $12.16   | $1.20   | $15.01    |
| 2019 | Credit card | 104,978 | $11.71   | $1.16   | $14.51    |

_The same pattern holds in 2018 and 2020._

**Insight:** Contrary to industry assumptions, cash transactions consistently generated a higher average total amount than credit cards across all periods (e.g., 2017: **$14.33** cash average vs. **$14.01** credit card average). This indicates a strong consumer preference for cash on longer, high-value routes```.

### 3. Zero-passenger trips
**Objective:** Audit and catch system hardware faults (trips with 0 passengers that billed a positive fare).

| **Year** | **Trips** | **Base fare** | **Revenue collected** |
|:--------:|:---------:|:-------------:|:---------------------:|
| 2017     | 1,754     | $33,164.33    | $35,529.09            |
| 2018     | 12,278    | $159,740.74   | $189,969.83           |
| 2019     | 11,627    | $148,705.80   | $177,698.56           |
| 2020     | 3,166     | $37,694.58    | $44,052.83            |

**Insight:** Uncovered a massive system hardware or logging software bug in **2018**, where zero-passenger trips exploded from **1,754 (2017)** to **12,278 (2018)**, capturing **$189,969.83** in unverified revenue.

### 4. Congestion
**Objective:** Profile trip durations and trip distances to map heavy traffic bottlenecks.
Speed was computed as distance divided by duration. A * 1.0 multiplier avoids SQL Server integer division, and a HAVING filter removes unrealistic durations.

```
CAST(AVG((trip_distance * 3600.0) /
    NULLIF(DATEDIFF(second, lpep_pickup_datetime, lpep_dropoff_datetime), 0))
    AS DECIMAL(10, 2)) AS Avg_Speed_MPH
```
| **Pickup zone** | **Drop-off zone** | **Trips** | **Avg distance (mi)** | **Avg speed (MPH)** |
|:---------------:|:-----------------:|:---------:|:---------------------:|:-------------------:|
| 52              | 65                | 6,630     | 1.05                  | 7.17                |
| 25              | 65                | 12,691    | 0.97                  | 7.51                |
| 123             | 149               | 957       | 1.53                  | 7.51                |
| 65              | 33                | 19,662    | 1.05                  | 7.64                |
| 97              | 25                | 31,483    | 1.01                  | 7.67                |

**Insight:** Isolated the worst transit corridor in **Brooklyn: Zone 52** to **Zone 65 (Red Hook to Downtown Brooklyn)**, charting a crawling speed of **7.17 MPH** across **6,630 trips**.

### 5. Yearly trips (after cleaning)
**Objective:** Measure the multi-year macro trend of traditional green taxi volume over time.

| **Year** |  **Trips** |
|:--------:|:----------:|
| 2017     | 11,740,640 |
| 2018     | 8,807,240  |
| 2019     | 5,629,584  |
| 2020     | 1,205,954  |

**Insight:** Charted a catastrophic **89.7%** drop in volume over **36 months**, plunging from **11.74 Million trips (2017)** down to **1.21 Million trips (2020)**. This highlights the combined structural pressure of rideshare expansion and pandemic shutdowns (with April 2020 experiencing a sharp 95.2% volume collapse).

</details>

## 💡Strategic Recommendations Developed
**1. Station vehicles near high-volume hubs** such as East Harlem North (Zone 74), which logged over 1.88M rides.

**2. Encourage early starts**. The 5-6 AM window pays the highest average fare per trip; maximize morning revenue before traffic peaks.

**3.Route around known bottlenecks** like the Downtown Brooklyn corridor at rush hour by adding speed maps to fleet tracking.

**4.Diversify revenue**. With street-hail volume down almost 90%, fleets could look at corporate courier contracts, medical transport or e-hail integration.

## ⚠️ Limitations
> [!NOTE]
>  Average fare per trip is not revenue per hour. Early-morning hours have fewer trips (for example, 8,786 trips at 5 AM in 2020), so the premium may not hold at scale.
> 
> The cash premium was not compared against trip distance, so the cause is unknown.
> 
> The 2018 rise in zero-passenger trips could be a meter or logging issue, but the data does not confirm the cause.
> 
> The 89.7% decline covers traditional green taxi trips after removing the rideshare records. It reflects both pandemic lockdowns and competition, and the two effects were not separated.

## 📂 Repository Structure
```text
├── DATA_DICTIONARY.md           # Detailed breakdown of business codes & metadata rules
├── SQL_Queries/
│   ├── 01_Data_Audit.sql        # Diagnostic scripts for missing parameter tracking
│   ├── 02_Table_Cleaning.sql    # SELECT INTO segregation and isolation pipeline scripts
│   └── 03_Business_Logic.sql    # 10 advanced business questions solved with analytic SQL
├── images/
│   └── 04_nyc_taxi_summary.png  # SQL analysis summary page highlighting key findings
└── README.md                    # Comprehensive project portfolio documentation
```

## 📒 Project Files

| File | Description |
| :--- | :--- |
| [**01_data_audit.sql**](https://github.com/Adaeze-Jennifer/nyc-green-taxi-analytics-etl/blob/main/SQL_Queries/01_data_audit.sql) | Multi-year data quality audit checking row counts and missing values across 2017–2020. |
| [**02_table_cleaning.sql**](https://github.com/Adaeze-Jennifer/nyc-green-taxi-analytics-etl/blob/main/SQL_Queries/02_table_cleaning.sql) | Filters out null `VendorID`, `trip_type`, and invalid records to build cleaned annual tables. |
| [**03_business_logic.sql**](https://github.com/Adaeze-Jennifer/nyc-green-taxi-analytics-etl/blob/main/SQL_Queries/03_business_logic.sql) | Runs 10 analytical queries covering pricing, operations, geospatial routing, and macro trends. |
| [**images/**](https://github.com/Adaeze-Jennifer/nyc-green-taxi-analytics-etl/tree/main/images) | Folder containing a SQL analysis summary page (`04`) highlighting key findings and business insights. |
| [**DATA_DICTIONARY.md**](https://github.com/Adaeze-Jennifer/nyc-green-taxi-analytics-etl/blob/main/DATA_DICTIONARY.md) | Reference documentation explaining dataset fields, business codes, and metadata rules. |
| [**README.md**](https://github.com/Adaeze-Jennifer/nyc-green-taxi-analytics-etl/blob/main/README.md) | Executive summary, methodology, key findings, business implications, and recommendations. |

### 👤 Contact & Connection
> **Name** Adaeze Jennifer Onuigbo
> 
> **Role** Data Analyst & Business Intelligence Analyst
> 
> **Connect** [Email](mailto:adaezeonuigbo15@gmail.com) | [LinkedIn](https://www.linkedin.com/in/adaezeonuigbo) | [GitHub](https://github.com/Adaeze-Jennifer) |

[Back to Top](#top)
