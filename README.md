# City-Bus-Passenger-Count-Analysis
Introduction

Urban public transport plays a crucial role in daily commuting. Understanding when buses are most crowded and when demand is low helps transport authorities improve scheduling, reduce overcrowding, and enhance passenger comfort.

This project, City Bus Passenger Count Analysis, focuses on analyzing hourly passenger traffic data using Python and data visualization techniques. The goal is to identify peak travel times, understand daily and weekly patterns, and visually represent passenger flow in an easy-to-understand format.

Write on Medium
This project was developed as part of Minor 1 — Data Visualization and includes meaningful extensions such as line plots and heatmaps.

Objective of the Project


The main objectives of this analysis are:

To simulate realistic city bus passenger data

To identify busiest and quietest travel hours

To analyze peak travel times

To visualize traffic patterns using clear and intuitive graphs

To demonstrate how data visualization helps in real-world decision-making

Dataset Description


Since real-world transport data is not always easily available, a synthetic dataset was generated using Python.

Dataset Features:


Time Duration: 30 days (1 month)

Frequency: Hourly data (24 hours per day)

Total Records: 720 entries

Columns Included:

Timestamp

Day of the Week

Hour of the Day

Passenger Count

Traffic Logic Used:


Weekdays:
High traffic during morning (7–9 AM) and evening (5–7 PM) rush hours

Weekends:
Moderate traffic during mid-day and evenings

Late Night:

Very low passenger count

Passenger count values were kept realistic by limiting them to a maximum bus capacity.

Analysis Performed

Peak Hour Analysis


The data was grouped by hour of the day to calculate average passenger count.
This helped identify:

Busiest hour of the day

Least crowded hour

Overall daily travel trends

Line Plot — Daily Passenger Trend



A line chart was used to express:

Average passenger count across all 24 hours

Clear visibility of rush hours

Smooth trend comparison throughout the day

This visualization makes it easy to understand how traffic increases and decreases during a typical day.


Press enter or click to view image in full size

A heatmap was used to represent:

Passenger density across days of the week

Hour-wise traffic intensity


Peak zones highlighted using color gradients

The heatmap provides an instant visual insight into:



Weekday vs weekend traffic
Most crowded day-hour combinations

Tools & Technologies Used


Python
Pandas — Data handling and analysis

NumPy — Data generation and randomness

Matplotlib — Plotting graphs

Seaborn — Advanced visualizations (heatmaps & line plots)

Real-World Applications


This type of analysis can help:

City transport authorities optimize bus schedules

Reduce overcrowding during peak hours

Improve fuel efficiency and operational planning

Support smart city transportation systems

Future Enhancements


Use real transport authority data

Add route-wise analysis

Predict future traffic using machine learning

Build an interactive dashboard using Power BI or Tableau




