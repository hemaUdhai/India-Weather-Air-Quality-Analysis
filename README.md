
# 🌦️ India's Weather & Air Quality Intelligence: A Data-Driven Environmental Analysis

End-to-end data analytics project using Python (Google Colab) and Power BI to understand the India's Weather Air Quality and Pollution Levels and Rainfall Distribution Among various seasons.

# 📑 Table of Contents
•	Project Overview
•	Objectives
•	Dataset Information
•	Tools & Technologies
•	Data Cleaning & Pre-Processing
•	Python EDA (Google Colab)
•	Data Modelling & DAX (Power BI)
•	Power BI Dashboard Overview
•	Key Insights
•	Business Recommendations
•	Limitations
•	Conclusion
•	Author

# 📊 Project Overview
* India's Weather and Air Quality Analysis is a Data Analytics project focused on exploring weather patterns and air pollution trends across different cities and states in India.
*The project combines multiple datasets containing daily weather information, city details, and air quality measurements into a unified dataset for comprehensive analysis. Python and Pandas were used for data cleaning, preprocessing, feature engineering, and Exploratory Data Analysis (EDA). Various visualizations were created to identify weather patterns, seasonal variations, pollution levels, and relationships between environmental factors.
*An interactive Power BI dashboard was developed to present key performance indicators (KPIs), city-wise and state-wise comparisons, seasonal trends, temperature variations, and air quality indicators.
*Business Domain - Environmental Analytics – Weather & Air Quality Monitoring.

# 🎯 Project Objectives

* Data Integration: Collect and combine multiple weather, city, and air quality datasets into a single structured dataset for comprehensive analysis.

* Data Cleaning & Preprocessing: Handle missing values, remove duplicate records, treat outliers, and ensure data consistency using Python and Pandas.

* Exploratory Data Analysis (EDA): Analyze weather conditions, air pollution levels, and environmental patterns using statistical techniques and visualizations.

* Seasonal Trend Analysis: Examine variations in temperature, humidity, rainfall, and AQI across different seasons.

* Air Quality Assessment: Identify pollution levels across Indian cities and analyze major pollutants such as PM2.5 and PM10.

* Relationship Analysis: Explore relationships between weather parameters and air quality indicators to understand possible environmental patterns.

* Interactive Dashboard Development: Create an interactive Power BI dashboard to visualize important KPIs, geographical distributions, seasonal trends, and city-wise comparisons.

* Data-Driven Insights: Identify key findings and provide meaningful recommendations to support environmental awareness and informed decision-making.

* Future Predictive Opportunities: Explore how historical weather and air quality data can support future forecasting and environmental monitoring.

# 🗂️ Dataset Information

* Domain: Project Domain -- Environmental Analytics
* Format CSV (Comma-Separated Values)
* Three Files Weather Daily, Cities, Air Quality India
* Interactions size 1,23,903 rows
* Location /Dataset folder in this repository
1.Weather Features
 * Maximum, minimum, and average temperature
 * Humidity
 * Rainfall and precipitation
 * Wind speed and wind direction
 * Seasonal weather information
2. Air Quality Features
 * Air Quality Index (AQI)
 * PM2.5 and PM10
 * NO2 (Nitrogen Dioxide)
 * SO2 (Sulfur Dioxide)
 * O3 (Ozone)
 * CO (Carbon Monoxide)
 * Dominant pollutant
3. Geographical Features
 * City
 * State
 * Region
 * Latitude
 * Longitude
 * Elevation
4. Derived Features
 * Year
 * Month
 * Month Name
 * Day
 * Season
 * Temperature Range
 * Rainfall Category
 * Temperature Category

# 🛠️ Tools & Technologies

🐍 Python in Google Colab – Pandas, NumPy (cleaning & transformation); Matplotlib, Seaborn (visualisation)
📊 Power BI – data modelling, DAX measures, interactive dashboard
🐙 GitHub – storage of raw and cleaned datasets
📁 CSV – data storage format

# 🔁 Project Flow
Data Collection → Data Integration → Data Cleaning → Feature Engineering → Exploratory Data Analysis → Power BI Dashboard → Insights & Recommendations

# 🧹 Data Cleaning & Pre-Processing
Data cleaning and preprocessing were performed using Python and Pandas to improve data quality, maintain consistency, and prepare the combined dataset for Exploratory Data Analysis (EDA) and Power BI dashboard development.

* 1.Initial Data Inspection
    * Loaded the combined CSV dataset using Pandas.
    * Examined the first few records using head().
    * Checked dataset dimensions using shape.
    * Inspected column names, data types, and non-null values using info().
    * Generated statistical summaries using describe().
      
* 2. Handling Missing Values
    * Identified missing values using isnull().sum().
    * Examined incomplete records across different columns.
    * Removed records containing missing values to maintain data completeness.
    * Verified that the final cleaned dataset contained no missing values.
      
* 3. Duplicate Removal
    * Checked for duplicate records using duplicated().
    * Removed duplicate records to avoid redundant observations.
    * Validated the dataset after duplicate removal.
      
* 4. Data Type Conversion
    * Converted the date column from object format to datetime format.
    * Converted the city column into categorical data type.
    * Ensured numerical columns were in appropriate data formats for analysis.
      
* 5. Data Validation
    * Performed validation checks to identify invalid numerical values.
    * Checked humidity values outside the 0–100 range.
    * Verified wind direction values within the 0–360 degree range.
    * Checked for negative precipitation values.
    * Checked for negative wind speed values.
    * No invalid values were identified in these validation checks.
      
* 6. Outlier Detection and Treatment
    * Identified outliers in important numerical columns using statistical techniques.
    * Applied the 1st and 99th percentile (Quantile) method to determine lower and upper limits.
    * Used the clip() function to cap extreme values within the calculated limits.
    * Rechecked the selected numerical columns to verify outlier treatment.
      
7. Feature Engineering
    * Created eight additional features to support detailed analysis:
      Feature	Description
Year	Extracted year from the date column.
Month	Extracted numerical month.
Month Name	Identified the month by name.
Day	Extracted day from the date column.
Season	Categorized records into seasons.
Temperature Range	Calculated the difference between maximum and minimum temperature.
Rainfall Category	Classified rainfall into meaningful categories.
Temperature Category	Grouped temperature values into categories.
<img width="625" height="359" alt="image" src="https://github.com/user-attachments/assets/2df9ed28-c885-411c-b547-e8ed64e2529d" />

#  📈 Exploratory Data Analysis (EDA)(Google Colab)
The notebook is organised in stages:
**•	Stage 1 – Problem definition & dataset selection:** load data, initial EDA
**•	Stage 2 – Data cleaning & pre-processing**
**•	Stage 3 – EDA & visualisations**
Visualisations created:
1. Python – Exploratory Data Analysis (EDA)
 * Univariate Analysis
   * Temperature Distribution – Histogram
   * Air Quality Index (AQI) Distribution – Histogram
   * Weather Parameters – Boxplots
   * Air Quality Indicators – Boxplots
   * Seasonal Distribution – Countplot
 * Bivariate Analysis
   * Average Temperature by Season – Bar Chart
   * Average AQI by Season – Bar Chart
   * PM2.5 vs AQI – Scatter Plot
   * PM10 vs AQI – Scatter Plot
   * Temperature vs AQI – Scatter Plot
   * Correlation Heatmap – Environmental Parameters
 * Multivariate & Grouped Analysis
   * City-Wise Average AQI – Grouped Analysis
   * Seasonal Pollution by City – Grouped Analysis
   * Temperature and AQI by Season
   * Weather and Air Quality Correlation Analysis
   * City-Wise and Seasonal Environmental Comparisons

🛠️ Visualization Tools
Tool	Purpose
Matplotlib	Statistical charts and data visualization
Seaborn	Statistical plots and correlation heatmaps
Pandas	Data aggregation and analysis
Power BI	Interactive dashboards and reporting
<img width="625" height="196" alt="image" src="https://github.com/user-attachments/assets/c3f4f172-bc30-4113-9b8b-9669ca3d31bb" />

# 🧩 Data Modelling & DAX (Power BI)
**●	Data Model:** Examined the dataset structure and identified relevant fields for visualization.
Organized numerical, categorical, and date fields for analysis. Used the unified dataset to create interactive visualizations without requiring additional table relationships.

**DAX measures and calculated columns used in the dashboard**

AQI Category = SELECTEDVALUE ('India_Weather_Air_Quality_Final updated'[india_aqi_category],"Multiple Categories")

Average AQI = AVERAGE ('India_Weather_Air_Quality_Final updated'[india_aqi])

Avg Humidity = AVERAGE ('India_Weather_Air_Quality_Final updated'[relative_humidity_2m_mean])

Avg Precipitation = ROUND (AVERAGE ('India_Weather_Air_Quality_Final updated'[precipitation_sum]),1) &"mm"

Avg Temperature = ROUND (AVERAGE ('India_Weather_Air_Quality_Final updated'[temperature_2m_mean]),1)

Average PM2.5 = ROUND (AVERAGE ('India_Weather_Air_Quality_Final updated'[pm2_5_mean]), 2)

Average PM10 = ROUND (AVERAGE ('India_Weather_Air_Quality_Final updated'[pm10_mean]), 2)

Avg US EPA AQI = AVERAGE ('India_Weather_Air_Quality_Final updated'[us_aqi_max])

Average Regional AQI = AVERAGE ('India_Weather_Air_Quality_Final updated'[india_aqi])

Avg Wind Speed = ROUND (AVERAGE ('India_Weather_Air_Quality_Final updated'[wind_speed_10m_max]),1) &" Kmph"

Count of Dominant_Pollutant = COUNT ('India_Weather_Air_Quality_Final updated'[dominant_pollutant])

Maximum AQI = MAX ('India_Weather_Air_Quality_Final updated'[india_aqi])

Total AQI Records = COUNT ('India_Weather_Air_Quality_Final updated'[india_aqi])

# 📊 Power BI Dashboard
Dashboard Features: The report has 4 pages: India Weather & Air Quality Analysis
Page 1: AQI INDEX ANALYSIS
•	Year, State, City, Region slicer
•	KPI Cards: Maximum AQI (333), Primary Pollutant(O3), AQI Category Api (Good)
•	AQI by City (Clustered Bar Chart)
•	AQI by State (Maps- Indian Air Quality Category state wise)
•	AQI Level Distribution (Donut Chart)
•	AQI Trend Over Time (Area Chart)
•	AQI Levels – AQI Levels Based on the values
•	Pollutant Occurrence Frequency (Clustered Bar Chart-Dominant Pollution according to the Air Quality
 <img width="1254" height="705" alt="Screenshot 2026-12-03 190723" src="https://github.com/user-attachments/assets/0618cc7f-2cbc-48b4-bf6a-6da3b490394b" />

Page 2: Indian Cities Weather Dashboard
•	Year and City slicers
•	KPI Cards: Avg Temp, Avg Precipitation, Avg Wind speed
•	Top 5 Cities with Highest Temperature – Clustered Bar Chart
•	Top 3 Cities Avg Temp, Humidity and AQI Comparison -Table
•	State Wise Indian Heat Map -State Wise Avg humidity and Avg Temperature
 <img width="1258" height="705" alt="Screenshot 2026-12-04 015510" src="https://github.com/user-attachments/assets/bbdd8dd2-59e7-4c4f-98aa-60f603092ed9" />

Page3: India’s Air Pollution Analysis Dashboard
•	KPI Cards: Avg AQI, Avg PM10, Avg PM2.5, Avg Temperature
•	State, Year, Month, City, Season Slicers
•	Region Pollution by State- Donut Chart-Region Wise Air Pollution by States weather North, south, West, east
•	Total Pollution by City- Stacked Bar Chart- Top 10 Cities
•	 Top 5 State wise AQI -Donut Chart
•	Region Pollution by City – Clustered Column Chart
•	AQI Category – Button Slicer 
•	Rainfall Category by Season – Funnel Chart
•	Monthly Trend of PM2.5 and PM10 – Line Chart
•	Monthly Pollution by Month- Year – Area Chart
 <img width="1266" height="709" alt="Screenshot 2026-12-04 022634" src="https://github.com/user-attachments/assets/4f39db87-976e-4dd7-81a2-f7d9cff62c3a" />

Page 4: Real Time Air Quality Across India
•	Real Time Air Quality Across India – Maps
•	India’s Weather and air quality Intelligence- Clustered Bar Chart
<img width="1326" height="739" alt="Screenshot 2026-12-04 044624" src="https://github.com/user-attachments/assets/6b01fead-f9e4-47e4-bff7-a243fc7d58a8" />

 # 🔍 Key Findings & Insights
 
🌡️ 1. Weather Pattern Analysis
  * Average temperature varies across different Indian cities and seasons.
  * Seasonal changes influence temperature, humidity, and rainfall patterns.
  * City-wise comparisons highlight geographical differences in weather conditions.

🌧️ 2. Seasonal Variations
  * Weather parameters show noticeable variations across different seasons.
  * Temperature and rainfall patterns help identify seasonal environmental changes.
  * Seasonal analysis provides insights into changing weather conditions across regions.

🌫️ 3. Air Quality Analysis
  * AQI levels vary considerably across different Indian cities.
  * PM2.5 and PM10 are important particulate pollutants associated with changes in air quality.
  * City-wise AQI comparisons help identify locations experiencing relatively higher pollution levels.

🏙️ 4. Geographical Pollution Patterns
  * State-wise and city-wise visualizations highlight regional differences in air quality.
  * Geographical analysis helps identify potential pollution hotspots.
  * Environmental conditions differ across regions, emphasizing the importance of location-based monitoring.

📈 5. Relationship Between Weather and Air Quality
  * Correlation analysis identified a strong positive relationship between PM2.5 and AQI in the analyzed dataset.
  * PM10 measurements also showed a strong relationship with other air quality indicators.
  * Comparing weather parameters with AQI helps explore possible relationships between atmospheric conditions and pollution levels.

**Provide the analysis insights:**
* Descriptive Analysis
 *  Identified overall weather conditions and air quality levels across different Indian cities.
 * 	Observed variations in average temperature, humidity, rainfall, and AQI.
 *  Identified cities and seasons with comparatively higher pollution levels.
 * Analysed the distribution of major air pollutants, including PM2.5 and PM10.
*  Diagnostic Analysis
 * 	Identified variations in air pollution across cities and seasons.
 * 	Observed relationships between particulate matter (PM2.5 and PM10) and AQI levels.
 * 	Analysed how weather conditions, such as temperature, humidity, and rainfall, vary with air quality.
 * 	Identified geographical and seasonal patterns that may contribute to changes in pollution levels.
* Predictive Analysis
 * 	Historical weather and air quality patterns can be used to forecast future AQI levels.
 * 	Seasonal pollution trends can help identify periods with a higher possibility of poor air quality.
 * 	Machine Learning models can be developed to predict temperature, rainfall, and pollution levels.
 * 	Predictive models can support early identification of potential environmental risks.
* Prescriptive Analysis
 * 	Focus on pollution control measures in cities experiencing higher AQI levels.
 * 	Encourage continuous monitoring of air quality across different regions.
 * 	Use weather and pollution forecasts to issue early warnings during unhealthy air quality conditions.
 * 	Support environmental planning and public awareness through data-driven insights.

# 💡 Business Recommendations

1. 🌫️ Strengthen Air Quality Monitoring

* Focus on continuous air quality monitoring in cities experiencing higher AQI levels.
* Regularly track major pollutants such as PM2.5 and PM10.
* Identify pollution hotspots to prioritize environmental monitoring efforts.
2. 🌳 Implement Pollution Control Measures
* Encourage green spaces and urban tree plantation initiatives.
* Promote public transportation and reduce excessive vehicle emissions.
* Support initiatives to control industrial and construction-related pollution.
3. 🌦️ Improve Weather Monitoring
* Monitor temperature, humidity, rainfall, and wind patterns across different regions.
* Use historical weather data to understand seasonal environmental changes.
* Strengthen weather monitoring and forecasting systems.
4. 📢 Develop Public Awareness & Early Warning Systems
* Provide timely information about unhealthy air quality conditions.
* Encourage people to follow appropriate precautions during high-pollution periods.
* Develop alert systems to communicate changes in AQI levels.
5. 🤖 Explore Predictive Analytics
* Implement Machine Learning models to forecast future AQI levels.
* Predict seasonal weather patterns using historical observations.
* Explore automated environmental monitoring and pollution alert systems.

# 🚀 Future Enhancements
1.Real-Time Data Integration
* Integrate live weather and air quality data through APIs.
* Automate data collection and updates for continuous environmental monitoring.
2. Predictive Analytics Using Machine Learning
* Develop Machine Learning models to forecast future AQI levels.
* Predict temperature, rainfall, and other weather conditions using historical data.
* Evaluate model performance using appropriate statistical metrics.
3. Health Impact Analysis
* Explore relationships between air pollution levels and potential health risks.
* Provide environmental awareness insights based on AQI categories.
4. Early Warning and Alert System
* Develop automated notifications for unhealthy AQI levels.
* Provide alerts based on predicted pollution conditions.
* Support timely environmental awareness and precautionary measures.

# 🏁 Conclusion
The India Weather & Air Quality Analysis project provided valuable insights into the relationship between weather conditions and air pollution across different cities and regions of India. By combining weather and air quality datasets, cleaning and preprocessing the data using Python and Pandas, and performing Exploratory Data Analysis (EDA), the project identified important patterns and variations in temperature, rainfall, humidity, wind speed, and air quality.
The analysis and Power BI dashboard helped visualize seasonal changes, city-wise pollution levels, temperature variations, and the distribution of major pollutants. These visualizations made it easier to identify regional differences and understand how environmental conditions vary across locations and seasons.
Overall, this project demonstrates how data analytics tools such as Python, Pandas, and Power BI can transform raw environmental data into meaningful insights. The findings can support better environmental monitoring, awareness, and data-driven decision-making. This project also highlights the importance of continuous weather and air quality monitoring to promote a healthier and more sustainable environment across India.

# 👩‍💻 Author
Hemavathi U | Aspiring Data Analyst
•	🐙 GitHub: [madhupriyasmp-del](https://github.com/madhupriyasmp-del/E-commerce-Customer-Churn-Analysis)
