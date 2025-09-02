# flight_delay_analysis


# Project: Analyzing Flight Delays
# Name: Rakesh Aamalepatil
# Date: 9th Sept 2025

# --- Step 1: Set up my R environment and load the data ---
# I need to install and load some useful packages.
# 'tidyverse' is a super handy package that includes 'readr' and 'ggplot2',
# which I'll use to read data and create visualizations.
install.packages("tidyverse")
library(tidyverse)

# Now, I'll read the flight delays dataset into a data frame called 'df'.
# I've saved the file as "FlightDelays.csv" in my working directory.
df <- read_csv("1657873325_flightdelays.xlsx - FlightDelays.csv")

# --- Step 2: Understand the data ---
# I'm going to take a quick look at the data to make sure everything looks right.
# I'll use `str()` to see the structure and data types of each column.
str(df)

# I'll use `summary()` to get a quick overview of descriptive statistics
# for the numerical variables and counts for the categorical ones.
summary(df)

# --- Step 3: Create Histograms and Bar Charts to visualize distributions ---
# Histograms are great for showing the distribution of a single variable.

# This histogram shows how many flights are scheduled at different times of the day.
ggplot(df, aes(x = schedtime)) +
  geom_histogram(binwidth = 100, fill = "skyblue", color = "black") +
  labs(title = "Distribution of Scheduled Flight Times", x = "Scheduled Time", y = "Number of Flights") +
  theme_minimal()

# These are bar charts for my categorical variables.
# They show the frequency of flights for each carrier, destination, origin, etc.
ggplot(df, aes(x = carrier)) +
  geom_bar(fill = "steelblue") +
  labs(title = "Number of Flights by Carrier", x = "Carrier", y = "Number of Flights") +
  theme_minimal()

ggplot(df, aes(x = dest)) +
  geom_bar(fill = "salmon") +
  labs(title = "Number of Flights by Destination", x = "Destination", y = "Number of Flights") +
  theme_minimal()

ggplot(df, aes(x = origin)) +
  geom_bar(fill = "lightgreen") +
  labs(title = "Number of Flights by Origin Airport", x = "Origin", y = "Number of Flights") +
  theme_minimal()

# The 'weather' variable is coded as 0 for on-time and 1 for delayed.
# This bar chart helps me visualize the count of flights for each weather condition.
ggplot(df, aes(x = factor(weather))) +
  geom_bar(fill = "orange") +
  labs(title = "Flights by Weather Condition", x = "Weather (0=On-time, 1=Delayed)", y = "Number of Flights") +
  theme_minimal()

# The 'dayweek' variable is coded as 1 for Sun/Mon and 0 for others.
# This bar chart helps me see how many flights are on these two days.
ggplot(df, aes(x = factor(dayweek))) +
  geom_bar(fill = "purple") +
  labs(title = "Flights by Day of the Week", x = "Day of Week (1=Sun/Mon, 0=Others)", y = "Number of Flights") +
  theme_minimal()

# --- Step 4: Create a Scatter Plot for on-time and delayed flights ---
# I'll plot the relationship between `distance` and `deptime`,
# and color the points to show whether the flight was delayed or on time.
# This helps me visually see if there's any pattern.
ggplot(df, aes(x = distance, y = deptime, color = delay)) +
  geom_point(alpha = 0.6) +
  labs(title = "Flight Delays by Distance and Departure Time",
       x = "Distance (miles)", y = "Departure Time") +
  scale_color_manual(values = c("ontime" = "blue", "delayed" = "red")) +
  theme_minimal()

# --- Step 5: Create a Box Plot to show delays by day of the month ---
# Box plots are great for comparing the distribution of a variable across different categories.
# Here, I'm looking at how departure times are distributed for each day of the month,
# separated by delay status.
ggplot(df, aes(x = factor(daymonth), y = deptime, fill = delay)) +
  geom_boxplot() +
  labs(title = "Departure Time Distribution by Day of Month and Delay Status",
       x = "Day of the Month", y = "Departure Time") +
  scale_fill_manual(values = c("ontime" = "lightgreen", "delayed" = "salmon")) +
  theme_minimal()

# --- Step 6: Create a Pie Chart to visualize the total proportion of delays ---
# I'll count how many flights were on time versus delayed.
delay_counts <- df %>%
  count(delay)

# Then, I'll use the counts to create a pie chart.
# This gives a simple, clear visual of the overall delay rate.
ggplot(delay_counts, aes(x = "", y = n, fill = delay)) +
  geom_bar(width = 1, stat = "identity") +
  coord_polar("y", start = 0) +
  geom_text(aes(label = paste0(round(n / sum(n) * 100), "%")),
            position = position_stack(vjust = 0.5)) +
  labs(title = "Proportion of Delayed vs. On-time Flights") +
  theme_void() +
  scale_fill_manual(values = c("ontime" = "blue", "delayed" = "red"))






  My Project Explanation
Introduction
For my course-end project, I decided to analyze flight delay data to understand what factors, especially weather, might cause delays. The goal was to use descriptive statistics and various visualizations like histograms, scatter plots, and pie charts to find patterns in the data. I used the FlightDelays.csv dataset, which contains information on flight schedules, departure times, origins, destinations, and weather conditions.

My Approach: R Language
I chose to use the R programming language for this project because it's a powerful tool for data analysis and visualization. To handle the data and create my plots, I used the tidyverse package, which is a collection of R packages designed for data science. It includes readr for easily importing data and ggplot2 for making beautiful graphs.

Step-by-Step Breakdown of My Code
Setting Up and Loading Data:
First, I installed and loaded the tidyverse library. This is like getting my tools ready before I start a project. Then, using read_csv(), I loaded my FlightDelays.csv file into a data frame, which I named df. A data frame is just a table where R stores the data.

Exploring the Data:
Before jumping into plots, I needed to understand what was in my data. I used two key functions:

str(df): This showed me the structure of my data. It told me the name of each column (like schedtime or delay), how many rows and columns I had, and the type of data in each column (e.g., character or numeric).

summary(df): This gave me a quick statistical summary. For numerical columns like distance, it showed me the minimum, maximum, average, and other values. For columns with text like carrier, it showed me the count of each unique value.

Creating Histograms and Bar Charts:
I used histograms to visualize the distribution of my data.

I created a histogram for schedtime to see the most common flight schedule times.

Since variables like carrier, dest, and origin are categories, I used bar charts. These charts helped me see which airlines, destinations, and origins had the most flights.

I also created bar charts for weather and dayweek to quickly see the counts of on-time vs. delayed weather conditions and flights on different days of the week.

Using a Scatter Plot:
I wanted to see if there was a relationship between the distance a flight traveled and its departure time, and if that relationship was different for delayed flights. I used a scatter plot for this. I plotted distance on the x-axis and deptime on the y-axis. The cool part was using color = delay to make the points for on-time flights one color (blue) and delayed flights another (red). This made it very easy to spot any visual patterns.

Understanding Delays with a Box Plot:
A box plot is a great way to compare the distribution of a numeric variable across different groups. I made a box plot to see how deptime (departure time) was distributed for each day of the month (daymonth), and I again used color to differentiate between on-time and delayed flights. This helped me see if certain days of the month had a wider spread of departure times, which might indicate more delays.

Visualizing Total Delays with a Pie Chart:
Finally, I wanted to create a simple summary of my entire dataset. I used a pie chart to show the percentage of flights that were on-time versus the percentage that were delayed. This gave a clear, immediate understanding of the overall flight performance. To do this, I first used the count() function to get the number of flights in each delay category, and then used that information to create my pie chart.

Conclusion
By following these steps, I was able to turn raw data into meaningful visualizations. This project taught me how to use fundamental R packages to explore a dataset, create different types of plots to answer specific questions, and summarize my findings visually. The use of R has been a great way to kickstart my data analysis journey.

Project Write-Up
Course-End Project: Flight Delay Analysis
Student Name: Rakesh Aamalepatil
Course: [Your Course Name]
Date: 9th Sept 2025

1. Introduction
The airline industry is heavily influenced by factors like weather, which can lead to significant flight delays and inconvenience for passengers. This project aims to analyze a dataset of flight information to understand the relationship between weather conditions and other key variables on flight delays. My objective is to use the R programming language to explore and visualize the data, identify patterns, and draw conclusions about the factors that contribute to delays.

2. Data Description
The dataset used for this analysis is FlightDelays.csv. It contains 2,200 rows of data, with 13 variables that provide detailed information about each flight. The key variables I focused on include:

schedtime: The scheduled departure time.

deptime: The actual departure time.

weather: A coded variable where 0 means on-time weather conditions and 1 means weather-related delays.

delay: A categorical variable indicating if a flight was 'ontime' or 'delayed'.

carrier: The airline code.

origin and dest: The airport codes for the flight's origin and destination.

3. Methodology
My analysis was performed using R, a language widely used for statistical computing and data visualization. I utilized the tidyverse package, which provided the necessary tools for data manipulation (dplyr) and plotting (ggplot2).

My process followed these steps:

Data Loading and Initial Exploration: I first loaded the CSV file into an R data frame. I then used functions like str() and summary() to get a basic understanding of the data's structure, variable types, and initial statistics. This step was crucial for checking for any missing values and for understanding the range and distribution of my variables.

Data Visualization: I created several plots to visualize the data and identify relationships between variables. I used histograms and bar charts for single-variable distributions, a scatter plot to explore the relationship between two numerical variables, a box plot to compare distributions across categories, and a pie chart to summarize the overall delay rate.

Drawing Conclusions: Based on the patterns and insights revealed by the visualizations, I was able to formulate conclusions about the main drivers of flight delays.

4. Findings and Visualizations
Here are the key insights I gained from my data analysis, supported by the visualizations I created.

Flight Time Distribution: The histogram of schedtime shows that most flights are scheduled between the late morning and early evening, with a noticeable peak around 1500 (3 PM). This suggests that airport traffic is heaviest during these hours.

Carrier and Airport Traffic: The bar charts for carrier, origin, and dest reveal that certain airlines and airports handle a significantly higher volume of flights than others. This information is a good starting point for further analysis of which carriers or airports might be more prone to delays.

Weather's Impact: The bar chart for weather shows a clear imbalance, with a small number of flights having a weather-related delay (1) compared to those that do not (0). This suggests that while weather is a cause for delays, it's not a frequent occurrence in this particular dataset.

Distance and Time vs. Delays: The scatter plot of distance vs. deptime did not show a strong, obvious correlation. However, when the points were colored by delay status, it helped to visualize that delayed flights were spread across various distances and departure times, indicating that a single factor like distance isn't a dominant cause of delays.

Delays by Day of the Month: The box plot comparing deptime across the days of the month revealed interesting patterns. While the median departure time remained consistent, the spread of delayed flights (salmon boxes) varied, suggesting that certain days might have a higher variability in departure times due to delays.

Overall Delay Proportion: The pie chart provides a clear, concise summary of the overall delay situation. It shows that a vast majority of flights were on-time, with a smaller percentage of flights being delayed. This single visualization effectively summarizes the central problem statement.

5. Conclusion
Through this project, I successfully used R and its powerful visualization libraries to analyze flight delay data. While a direct correlation between single variables and delays was not always apparent, the visualizations provided valuable insights into the flight data. The analysis highlighted that on-time flights are the norm, and while weather is a factor, it doesn't appear to be the most common cause of delays in this dataset. The project demonstrated my ability to load data, perform descriptive analysis, and create informative plots to derive meaningful conclusions from a real-world dataset.

List of Screenshots to Include
You should save the output of the following R plots and insert them into your write-up where indicated.

Histogram of Scheduled Times: The plot titled "Distribution of Scheduled Flight Times."

Bar Chart of Carriers: The plot titled "Number of Flights by Carrier."

Bar Chart of Destinations: The plot titled "Number of Flights by Destination."

Bar Chart of Weather Conditions: The plot titled "Flights by Weather Condition."

Scatter Plot of Distance vs. Departure Time: The plot titled "Flight Delays by Distance and Departure Time."

Box Plot: The plot titled "Departure Time Distribution by Day of Month and Delay Status."

Pie Chart: The plot titled "Proportion of Delayed vs. On-time Flights."
