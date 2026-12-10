Kaggle taxi trips data wrangling and analysis
## New York City Taxi Trip Duration

Kaggle playground to predict the total ride duration of taxi trips in New York City. 
# 🚕 NYC Taxi Trip Duration – Data Wrangling & Analysis

## 📌 Objective
Analyze New York City taxi trip data from the Kaggle playground competition to understand what affects **total ride duration**, and prepare the data for a prediction model.

## 📂 Dataset
- **Source:** Kaggle – NYC Taxi Trip Duration
- **Includes:** pickup & dropoff date/time, pickup & dropoff coordinates, passenger count, vendor ID, and trip duration (in seconds)

## 🛠 Tools Used
Python • Pandas • NumPy • Matplotlib • Seaborn • Jupyter Notebook

## 🔍 What I Did
1. **Data cleaning & wrangling** – handled outliers in trip duration, converted date/time columns, and created new features (hour, weekday, month)
2. **Exploratory data analysis** – studied distributions and correlations between variables
3. **Visualization** – histograms, bar charts and time-series plots to show trends

## 📊 Key Insights
- Trip duration is **heavily right-skewed**, so a **log transformation** makes it close to a normal distribution
- **Trip volume changes by hour** – lowest in the early morning (around 3–5 AM) and highest in the evening
- **Daily pickups follow a clear weekly cycle**, rising and falling in a repeating pattern
- **Average trip duration** varies by hour and weekday, which points to traffic congestion during busy times
- Most trips carry **1 passenger**, and the two vendors show similar trip patterns

## ✅ Conclusion
Time-based features (hour, weekday, month) and trip distance are strong drivers of ride duration and are useful inputs for a prediction model.

## 🚀 Next Steps
- Calculate trip distance from coordinates (Haversine formula)
- Build regression models (Linear Regression, Random Forest, XGBoost) to predict duration
### First part - Data exploration
The first part is to analyze the dataframe and observe correlation between variables.
![Distributions](https://github.com/alexattia/Data-Science-Projects/blob/master/KaggleTaxiTrip/pic/download.png)
![Rush Hour](https://github.com/alexattia/Data-Science-Projects/blob/master/KaggleTaxiTrip/pic/rush_hour.png)

### Second part - Clustering
The goal of this playground is to predict the trip duration of test set. We know that some neighborhoods are more congested. So, I used K-Means to compute geo-clusters for pickup and drop off.
![Cluster](https://github.com/alexattia/Data-Science-Projects/blob/master/KaggleTaxiTrip/pic/nyc_clusters.png)

### Third part - Cleaning and feature selection 
I have found some odd long trips : one day trip with a mean spead < 1km/h.   
![Outliners](https://github.com/alexattia/Data-Science-Projects/blob/master/KaggleTaxiTrip/pic/outliners.png)
I have removed these outliners.  

I also added features from the data available : Haversine distance, Manhattan distance, means for clusters, PCA for rotation.

### Forth part - Prediction
I compared Random Forest and XGBoost.  
Current Root Mean Squared Logarithmic error : 0.391

Feature importance for RF & XGBoost
![Feature importance](https://github.com/alexattia/Data-Science-Projects/blob/master/KaggleTaxiTrip/pic/feat_importance.png)
=======
# Keggle-Taxi-Trips
>>>>>>> 56c2054e5b559d887a247a8e4baddbeaf0882668
