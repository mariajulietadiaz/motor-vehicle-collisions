# Motor Vehicle Collisions in New York City: Data Analysis and SARIMA Modeling

## Introduction
This project analyzes motor vehicle collisions in New York City. Using publicly available data, it explores patterns in accidents, contributing factors, locations, and trends over time. The goal is to better understand when, where, and why accidents happen and to forecast future trends.

## Loading the Libraries
The notebook uses Python libraries for data processing, visualization, mapping, and statistical analysis:
- `numpy`, `pandas`
- `matplotlib`, `seaborn`, `plotly`
- `folium`, `geopandas`, `geopy`
- `scipy`, `statsmodels`, `pmdarima`
- `tqdm`  

## Fetching the Data
Data is obtained from the NYC Open Data portal, focusing on motor vehicle collisions. It includes information on location, time, contributing factors, and severity of accidents.

## Data Overview and Cleaning
- Examine the dataset for missing or inconsistent values  
- Impute missing borough information  
- Correct erroneous coordinates  

## Accident Analysis
- Explore accident trends by hour, day, and borough  
- Analyze the top causes of accidents and their relation to deaths and injuries  
- Examine vehicle types involved in accidents and fatalities  
- Calculate borough-specific accident metrics  

## Accident Location Visualization
- Create interactive maps and heatmaps showing accident density over time  

## Time-Series Prediction Model
- Decompose accident counts into daily, weekly, and monthly series  
- Check stationarity of the series  
- Fit SARIMA models to forecast accident trends  
- Evaluate model performance and select the best model  
- Forecast future accident counts  
