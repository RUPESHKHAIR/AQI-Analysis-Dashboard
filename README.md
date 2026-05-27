
# AQI Analysis Dashboard Project

### Dashboard Link : https://app.powerbi.com/groups/me/reports/9760da02-8ed1-475b-ae5d-746f789e3920?experience=power-bi

## Project Overview

This project is an interactive **AQI Analysis Dashboard** developed using **Power BI** and Excel data to analyze air quality across different states, cities, and pollutants in India.

The dashboard helps users understand:

* Air Quality Index (AQI) levels
* Polluted states and cities
* Primary pollutants
* AQI trends over time
* Distribution of AQI categories
* Pollutant occurrence frequency

The dashboard provides a clear visual representation of pollution data and helps in identifying highly polluted regions for better environmental monitoring and decision-making.

---

## Project Objectives

* Monitor air quality across India.
* Identify highly polluted cities and states.
* Analyze AQI trends over time.
* Detect major pollutants affecting air quality.
* Categorize AQI levels into Good, Moderate, Poor, etc.
* Support environmental awareness and decision-making.

---

## Tools & Technologies Used

* **Power BI Desktop**
* **Microsoft Excel**
* **DAX (Data Analysis Expressions)**
* **Power Query**
* **Data Visualization Techniques**

---

## Dataset Information

The dataset contains:

* AQI values
* State names
* City names
* Area information
* Pollutant details
* Monitoring station data
* Date and time information

---

## Data Preparation Steps

### 1] Data Loading

* Imported Excel dataset into Power BI Desktop.
* Verified data types and relationships.

---

### 2] Data Cleaning

Performed using Power Query:

* Removed null values
* Corrected data types
* Handled duplicate records
* Standardized pollutant names

---

### 3] Calendar Table Creation

Created a separate Calendar Table for:

* Year-wise filtering
* Month-wise trend analysis

### Example DAX:

```DAX
Calendar Table =
CALENDAR(MIN(day_wise_aqi_data[date]),
MAX(day_wise_aqi_data[date]))
```

---

## Dashboard Features

### 1] KPI Cards

The dashboard displays:

* Maximum AQI
* Primary Pollutant
* AQI Category
* Average AQI

Example:

* Max AQI = 384
* Primary Pollutant = PM10
* AQI Category = Moderate

---

### 2] AQI by State Map

* Interactive map visualization
* Displays AQI levels across Indian states
* Bubble size represents pollution intensity

---

### 3] AQI by City

Bar chart showing cities with highest AQI values.

Example:

* Visakhapatnam
* Vatva
* Virar
* Vrindavan

---

### 4] AQI Level Distribution

Donut chart representing AQI categories:

* Good
* Moderate
* Poor
* Unhealthy
* Very Unhealthy
* Hazardous

---

### 5] Pollutant Occurrence Frequency

Shows most common pollutants:

* PM10
* PM2.5
* CO
* NO2
* SO2

PM10 and PM2.5 are the most frequently occurring pollutants.

---

### 6] AQI Trend Over Time

Line chart used to monitor AQI trends monthly and yearly.

This helps identify:

* Seasonal pollution patterns
* Pollution spikes
* Trend fluctuations

---

## AQI Categories Used

| AQI Range | Category       |
| --------- | -------------- |
| 0–50      | Good           |
| 51–100    | Moderate       |
| 101–150   | Poor           |
| 151–200   | Unhealthy      |
| 201–300   | Very Unhealthy |
| 301+      | Hazardous      |

---

## Key Insights

### Moderate AQI Dominates

Most regions fall under the **Moderate AQI category**, indicating acceptable air quality but possible health concerns for sensitive individuals.

---

### PM10 is the Major Pollutant

PM10 is identified as the most common and dominant pollutant affecting air quality.

---

### Highly Polluted Cities

Some cities show significantly high AQI levels, indicating severe pollution conditions.

---

### AQI Variation Across States

Northern and industrial regions show comparatively higher AQI values than other areas.

---

### Seasonal AQI Trends

AQI levels fluctuate monthly due to:

* Weather conditions
* Industrial emissions
* Traffic pollution
* Crop burning

---

## Power BI Visuals Used

* KPI Cards
* Donut Charts
* Bar Charts
* Line Charts
* Map Visuals
* Slicers
* Gauge Chart

---

## DAX Measures Used

### Average AQI

```DAX
Average AQI = AVERAGE(day_wise_aqi_data[aqi_value])
```

---

### Maximum AQI

```DAX
Max AQI = MAX(day_wise_aqi_data[aqi_value])
```

---

### Count of Records

```DAX
Count by Rows = COUNTROWS(day_wise_aqi_data)
```

---

## Dashboard Design Features

* Dark Theme UI
* Interactive Filters
* Dynamic Visuals
* Responsive Layout
* State and Year Slicers

---

## Business & Environmental Benefits

This dashboard helps:

* Government agencies monitor pollution
* Environmental organizations analyze air quality
* Citizens understand pollution levels
* Researchers identify pollution trends

---

## Skills Demonstrated

* Data Cleaning
* Data Modeling
* Dashboard Design
* DAX Calculations
* Data Visualization
* Environmental Data Analysis
* Business Intelligence

---

## Conclusion

The AQI Analysis Dashboard transforms raw pollution data into meaningful visual insights using Power BI.
It enables effective monitoring of air quality, pollutant trends, and environmental conditions across different regions of India.
The dashboard supports better awareness, analysis, and decision-making related to environmental health and pollution control.

