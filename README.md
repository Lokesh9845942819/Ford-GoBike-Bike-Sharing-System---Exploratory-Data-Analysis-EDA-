# Ford-GoBike-Bike-Sharing-System---Exploratory-Data-Analysis-EDA-

##  Project Overview

This project performs **Exploratory Data Analysis (EDA)** on the **Ford GoBike Bike Sharing System** dataset to understand customer riding behavior, trip patterns, and factors affecting bike usage. The analysis helps uncover valuable business insights that can improve operational efficiency and enhance customer experience.

---

##  Problem Statement

The Ford GoBike Bike Sharing System records thousands of bike trips every day. Understanding how customers use the service is essential for improving bike allocation, station management, and customer satisfaction.

This project analyzes the dataset to identify usage trends, customer behavior, and the factors influencing trip duration.

---

##  Business Objectives

- Analyze average trip duration.
- Study the effect of month and season on trip duration.
- Analyze how user type affects trip duration.
- Identify peak riding hours and days.
- Understand customer demographics.
- Provide business recommendations based on data insights.

---

##  Dataset Information

The dataset contains bike-sharing trip records from **2018** and includes:

- Trip Duration
- Start Time
- End Time
- Start Station
- End Station
- Bike ID
- User Type
- Member Gender
- Member Birth Year

---

##  Data Cleaning & Preprocessing

The following preprocessing steps were performed:

- Merged all monthly datasets into one dataset
- Removed duplicate records
- Handled missing values
- Converted date columns into datetime format
- Created new features:
  - Duration (Minutes)
  - Member Age
  - Month
  - Day of Week
  - Hour
- Removed unrealistic age values

---

##  Exploratory Data Analysis

The following visualizations were created:

- Distribution of Trip Duration
- Average Trip Duration by Month
- Average Trip Duration by User Type
- User Type Distribution
- Number of Trips by Month
- Gender Distribution
- Average Trip Duration by Gender
- Trips by Day of Week
- Trips by Hour
- Top Start Stations
- Top End Stations
- Age Distribution
- Trip Duration vs Age
- Correlation Heatmap
- Pair Plot

---

##  Key Insights

- Most bike trips are short and used for daily commuting.
- Subscribers make the majority of bike trips.
- Customers generally have longer trip durations than subscribers.
- Peak demand occurs during weekday morning and evening commuting hours.
- The majority of riders belong to the 25–35 age group.
- Popular stations are located near major transportation hubs.
- Monthly variations indicate that seasonal factors influence bike usage.

---

##  Business Recommendations

- Increase bike availability at high-demand stations.
- Improve bike redistribution during peak hours.
- Introduce promotional offers during low-demand periods.
- Expand subscriber membership programs.
- Target young adults through marketing campaigns.
- Use demand patterns for efficient station management.

---

##  Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---





---

## 📌 Conclusion

The exploratory analysis provides meaningful insights into customer riding behavior and operational trends. The findings can help improve bike allocation, optimize station management, and support data-driven decision-making for the Ford GoBike Bike Sharing System.

---

## 👨‍💻 Author

**Lokesh Rawal**

