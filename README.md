✈️ Flight Dataset Analysis — End-to-End Project Report

🧩 Project Overview

This project focuses on analyzing flight data to uncover patterns related to airlines, routes, departure & arrival times, flight durations, and ticket prices.
The main goal was to explore trends in the aviation sector using real-world flight data and extract meaningful insights through data cleaning, visualization, and exploratory analysis.

🎯 Objective

To perform a detailed Exploratory Data Analysis (EDA) on the flight dataset and understand:

* Which airlines operate most frequently
* How departure and arrival times affect flight frequency
* Which routes are most popular
* How flight duration and price vary across airlines and routes
* Key patterns that can help travelers and airlines make data-driven decisions

📦 Dataset Description

The dataset used is named `airlines_flights_data.csv`, containing flight-related information such as:

* Airline – Name of the airline company
* Source & Destination City – Starting and ending points of the journey
* Route – Specific path taken by the flight
* Departure & Arrival Time – Categories like morning, afternoon, evening, night
* Duration – Total hours of the flight
* Price – Ticket cost of the flight

The dataset was first loaded using `pandas` and inspected using `.info()` and `.describe()` to understand its structure and basic statistics.

🧹 Data Cleaning & Preprocessing

* Removed unnecessary columns (like index) to simplify the dataset.
* Checked for missing values using `.isnull().sum()`.
* Verified the validity of duration and price columns by identifying outliers (very low or high values).
* Ensured the dataset was ready for visualization and statistical analysis.

🔍 Exploratory Data Analysis (EDA)

✈️ 1. Airlines Frequency

Each airline’s flight count was analyzed and visualized.
The bar chart clearly showed which airlines operate the most flights.
Airlines with higher frequencies likely have larger market shares or broader route networks.

📊 Insight: A few airlines dominated the dataset, while smaller ones had significantly fewer flights.

🕓 2. Departure & Arrival Time Patterns

Flights were categorized based on departure and arrival times (Morning, Afternoon, Evening, Night).
Dual bar plots were created to visualize both distributions.
Departure times showed peaks during morning and evening hours — typical for business travelers.
Arrival times were more spread out, reflecting both short-haul and long-haul routes.

📊 Insight: The most common departure window was Morning, while Evening was most frequent for arrivals.

🛣️ 3. Route Analysis

The dataset included multiple routes connecting various cities.
The top routes were visualized using horizontal bar graphs.
Some popular connections appeared multiple times across different airlines.

📊 Insight: High-frequency routes usually connect major metropolitan cities — hubs with high travel demand.

💸 4. Price Distribution

The price column was analyzed using histograms and box plots.
There was a large variation in ticket prices across airlines and routes.
Outliers were observed at both low and high ends — possibly due to discounts or luxury flights.

📊 Insight: Price distribution was right-skewed, meaning most tickets were in the lower range with a few very expensive ones.


⏱️ 5. Duration vs Price

To understand how duration affects pricing:
Scatter plots and box plots were used to study the relationship.
Longer flights generally had higher prices, but airline-specific differences existed.

📊 Insight: While longer flights tended to cost more, some airlines offered cheaper long-duration flights, possibly due to stopovers or competition.

💡 Key Insights Summary

1. Morning departures and evening arrivals are most common.
2. A few airlines dominate the number of flights, showing market concentration.
3. Popular routes are mostly between major cities.
4. Ticket prices vary greatly depending on the airline and route.
5. Flight duration moderately correlates with price but is influenced by airline pricing strategy.

🧭 Conclusion

This analysis provided a clear understanding of the flight industry’s operational and pricing patterns.
It can help:

* Travelers identify cheaper time slots or routes.
* Airlines optimize schedules and pricing.
* Analysts forecast trends in air travel based on frequency and time-of-day analysis.

