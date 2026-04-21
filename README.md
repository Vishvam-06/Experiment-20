# Experiment-20

## Aim
To perform Exploratory Data Analysis (EDA) on a COVID-19 dataset using the pandas library for data manipulation and cleaning, and to visualize the global spread of the virus using interactive choropleth maps with plotly.express.

## Theory
Analyzing real-world datasets like the COVID-19 records requires a combination of data preprocessing, feature engineering, and visualization techniques to extract meaningful insights.

Data Preprocessing & Cleaning: Raw data often contains unnecessary columns or incorrect data types. Steps like dropping irrelevant identifiers (e.g., Serial Numbers) and converting text-based dates into machine-readable datetime objects are critical for time-series analysis.

Feature Engineering: Sometimes, the provided data doesn't explicitly contain the exact metrics needed. By utilizing existing columns, new features can be calculated. For example, calculating Active Cases by subtracting Recovered and Deaths from Confirmed cases.

Data Aggregation (Grouping): The groupby() function in pandas is an essential tool for aggregating data. It allows us to group granular data (like daily province-level reports) into broader summaries, such as total cases per country or total cases worldwide on a specific date.

Geospatial Visualization (Choropleth Maps): A choropleth map is a thematic map where geographical areas are colored or shaded in proportion to a specific statistical variable (like the number of confirmed COVID cases). Using libraries like Plotly Express allows for the creation of interactive maps, making it much easier to comprehend the global scale and distribution of the pandemic.


## Topics Covered in the Notebook
Loading and inspecting the covid_19_data.csv dataset.

Data cleaning: Dropping irrelevant columns (SNo, Last Update).

Data type conversion: Changing date strings to datetime64[ns] and converting case counts to integers.

Feature creation: Calculating Active cases mathematically.

Time-based filtering: Extracting and analyzing data specifically for the latest recorded date.

Global Aggregation: Grouping data by Country/Region to find top affected nations (e.g., US, India, Brazil).

Data Visualization: Generating interactive World Maps (Choropleth) for Confirmed and Recovered cases.

Regional Analysis (India): Filtering the dataset to perform a deep-dive analysis on Indian states (Province/State), ultimately identifying the state with the maximum confirmed cases.

## Conclusion
Through this experiment, a comprehensive analysis of the COVID-19 dataset was successfully conducted. The data was efficiently cleaned, transformed, and aggregated using pandas to track active cases and observe historical trends. Furthermore, utilizing Plotly Express to plot geographical choropleth maps provided a clear, interactive visual representation of the pandemic's global impact.
