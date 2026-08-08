# 🍽️ Zomato Customer Data Analysis

![Python](https://img.shields.io/badge/Python-3.13-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4C72B0)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Status](https://img.shields.io/badge/Project-Completed-success)

> **An exploratory data analysis project to understand restaurant
> preferences, customer ratings, votes, spending patterns, and
> online/offline ordering behavior using Zomato restaurant data.**

------------------------------------------------------------------------

## 📌 Project Overview

This project performs an **Exploratory Data Analysis (EDA)** on Zomato
restaurant data.

The analysis focuses on understanding customer behavior and restaurant
trends through data cleaning, aggregation, and visualization. The
notebook answers six practical business questions related to restaurant
categories, customer votes, ratings, spending, and ordering modes.

The dataset contains **148 restaurant records and 7 attributes**.

------------------------------------------------------------------------

## 🎯 Objectives

The project aims to answer the following questions:

1.  What type of restaurant do the majority of customers order from?
2.  How many votes has each type of restaurant received from customers?
3.  What ratings have the majority of restaurants received?
4.  What is the average spending per order for couples?
5.  Which mode --- online or offline --- has received the higher
    ratings?
6.  Which type of restaurant receives more offline orders and could
    therefore be targeted with special offers?

------------------------------------------------------------------------

## 🗂️ Dataset

The dataset used in this project is:

``` text
Zomato+data+.csv
```

### Dataset Dimensions

-   **Rows:** 148
-   **Columns:** 7
-   **Missing Values:** None

### Features

  Column                          Description
  ------------------------------- -----------------------------------------------------
  `name`                          Name of the restaurant
  `online_order`                  Whether online ordering is available (`Yes` / `No`)
  `book_table`                    Whether table booking is available (`Yes` / `No`)
  `rate`                          Restaurant rating
  `votes`                         Number of customer votes
  `approx_cost(for two people)`   Approximate cost for two people
  `listed_in(type)`               Restaurant category/type

------------------------------------------------------------------------

## 🧰 Technologies & Libraries

The project was developed using Python and Jupyter Notebook.

### Libraries Used

``` python
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
```

  Technology             Purpose
  ---------------------- -----------------------------------------------
  **Python**             Core programming language
  **Pandas**             Data loading, cleaning, grouping and analysis
  **NumPy**              Numerical operations
  **Matplotlib**         Data visualization
  **Seaborn**            Statistical visualization
  **Jupyter Notebook**   Interactive development and analysis

------------------------------------------------------------------------

## 🔄 Project Workflow

``` text
Dataset
   │
   ▼
Data Loading
   │
   ▼
Data Inspection
   │
   ├── Check Null Values
   ├── Check Data Types
   └── Understand Dataset Structure
   │
   ▼
Data Cleaning
   │
   └── Convert Rating into Numerical Format
   │
   ▼
Exploratory Data Analysis
   │
   ├── Restaurant Type Analysis
   ├── Vote Analysis
   ├── Rating Distribution
   ├── Spending Analysis
   ├── Online vs Offline Rating Analysis
   └── Online/Offline Order Analysis
   │
   ▼
Visualizations
   │
   ├── Count Plot
   ├── Line Plot
   ├── Histogram
   ├── Box Plot
   └── Heatmap
   │
   ▼
Business Insights & Conclusions
```

------------------------------------------------------------------------

# 🧹 Data Cleaning

## Checking Missing Values

The dataset was checked for null values using:

``` python
df.isnull().sum()
```

The analysis confirmed that **there are no null values** in the dataset.

## Checking Data Types

``` python
df.dtypes
```

Initially, the `rate` column was stored as an object because ratings
were represented in the format:

``` text
4.1/5
3.8/5
3.7/5
```

### Converting the Rating Column

A custom function was created to remove `/5` and convert the rating into
a floating-point number:

``` python
def handleRate(value):
    value = str(value).split("/")
    value = value[0]
    return float(value)

df["rate"] = df["rate"].apply(handleRate)
```

After cleaning, the `rate` column became a numerical column.

------------------------------------------------------------------------

# 📊 Exploratory Data Analysis

## 1. Restaurant Type Analysis

A Seaborn count plot was used to determine the distribution of
restaurant types.

``` python
sns.countplot(x=df['listed_in(type)'])
plt.xlabel("Type of restaurant")
plt.show()
```

### 🔎 Insight

**Dining** is the dominant restaurant category in the dataset and is
preferred by a larger number of individuals.

------------------------------------------------------------------------

## 2. Votes by Restaurant Type

The total number of customer votes for each restaurant type was
calculated using `groupby()`.

``` python
grouped_data = df.groupby('listed_in(type)')['votes'].sum()

result = pd.DataFrame({
    'votes': grouped_data
})
```

### 🔎 Insight

The **Dining** category received the highest number of customer votes in
the analysis.

------------------------------------------------------------------------

## 3. Restaurant Rating Distribution

A histogram was used to understand how restaurant ratings are
distributed.

``` python
plt.hist(df['rate'], bins=10)
plt.title("Ratings Distribution")
plt.show()
```

### 🔎 Insight

Most restaurants have ratings concentrated around the **3.5--4.0
range**.

------------------------------------------------------------------------

## 4. Spending Analysis

The `approx_cost(for two people)` column was analyzed to understand
spending behavior.

``` python
couple_data = df['approx_cost(for two people)']

couple_data.describe()
```

### 📈 Statistical Summary

  Metric                Value
  ----------------- ---------
  Count                   148
  Mean                ₹418.24
  Minimum                ₹100
  25th Percentile        ₹200
  Median                 ₹400
  75th Percentile        ₹600
  Maximum                ₹950

A count plot was also used to identify common spending levels.

### 🔎 Insight

The notebook observes that a major number of couples spend approximately
**₹300** on food orders.

The average spending across the dataset is approximately **₹418.24 for
two people**.

------------------------------------------------------------------------

## 5. Online vs Offline Ratings

A box plot was used to compare ratings between restaurants that provide
online ordering and those that do not.

``` python
plt.figure(figsize=(8, 6))

sns.boxplot(
    x='online_order',
    y='rate',
    data=df
)

plt.show()
```

### 🔎 Insight

According to the analysis, **online orders received higher ratings
compared with offline orders**.

------------------------------------------------------------------------

## 6. Offline Orders by Restaurant Type

A pivot table and heatmap were used to analyze the relationship between
restaurant type and online ordering availability.

``` python
pivot_table = df.pivot_table(
    index='listed_in(type)',
    columns='online_order',
    aggfunc='size',
    fill_value=0
)

sns.heatmap(
    pivot_table,
    annot=True,
    cmap="YlGnBu",
    fmt='d'
)

plt.title("Heatmap")
plt.xlabel("Online Order")
plt.ylabel("Listed In (Type)")
plt.show()
```

### 🔎 Insight

The analysis concludes that:

-   **Dining restaurants receive more offline orders.**
-   **Cafes and other restaurant types primarily receive online
    orders.**

This provides a useful basis for targeted promotional offers.

------------------------------------------------------------------------

# 💡 Key Findings

  Business Area                    Finding
  -------------------------------- ----------------------------------
  🏪 Dominant restaurant type      Dining
  🗳️ Highest vote category         Dining
  ⭐ Common rating range           3.5 -- 4.0
  💰 Average cost for two          ₹418.24
  💸 Minimum cost                  ₹100
  💰 Maximum cost                  ₹950
  🛵 Higher-rated order mode       Online
  🏬 More offline orders           Dining
  📱 Primarily online categories   Cafes and other restaurant types

------------------------------------------------------------------------

# 📌 Business Recommendations

Based on the analysis, the following strategies can be considered:

### 1. Target Dining Customers

Dining restaurants form a major part of the dataset and receive
substantial customer engagement. Zomato can design campaigns
specifically around this category.

### 2. Promote Offline-to-Online Conversion

Since Dining restaurants receive more offline orders, Zomato could
introduce:

-   Online-order discounts
-   Cashback offers
-   Restaurant-specific coupons
-   Loyalty rewards

to encourage customers to place orders online.

### 3. Focus on Online Ordering

Online ordering is associated with higher ratings in this analysis.
Improving the online ordering experience could therefore help maintain
customer satisfaction.

### 4. Target Cafes with Digital Offers

Cafes and other restaurant categories primarily receive online orders,
making them suitable for:

-   Online-exclusive discounts
-   Combo offers
-   Promotional campaigns
-   App-based rewards

------------------------------------------------------------------------

# 📈 Visualizations

The project uses the following visualizations:

-   **Count Plot** --- Restaurant type distribution
-   **Line Plot** --- Votes by restaurant type
-   **Histogram** --- Rating distribution
-   **Count Plot** --- Spending distribution
-   **Box Plot** --- Online vs offline ratings
-   **Heatmap** --- Restaurant type vs online ordering

These visualizations make the patterns in the dataset easier to
interpret.

------------------------------------------------------------------------

# 📁 Project Structure

``` text
Zomato-Customer-Data-Analysis/
│
├── 📓 zomato_case_study.ipynb
├── 📊 Zomato+data+.csv
└── 📄 README.md
```

------------------------------------------------------------------------

# 🚀 How to Run the Project

## 1. Clone the Repository

``` bash
git clone https://github.com/your-username/Zomato-Customer-Data-Analysis.git
```

## 2. Navigate to the Project

``` bash
cd Zomato-Customer-Data-Analysis
```

## 3. Install Required Libraries

``` bash
pip install pandas numpy matplotlib seaborn jupyter
```

## 4. Launch Jupyter Notebook

``` bash
jupyter notebook
```

## 5. Open the Notebook

Open:

``` text
zomato_case_study.ipynb
```

Make sure the dataset file:

``` text
Zomato+data+.csv
```

is located in the same directory as the notebook.

Then run the notebook cells sequentially.

------------------------------------------------------------------------

# 🎯 Conclusion

This project demonstrates how exploratory data analysis can be used to
extract meaningful business insights from restaurant data.

The analysis shows that **Dining** is the dominant restaurant category
and receives significant customer votes. Restaurant ratings are mainly
concentrated around the **3.5--4.0 range**. The average approximate
spending for two people is **₹418.24**, while ₹300 appears as a major
spending level in the dataset.

The comparison of ordering modes indicates that **online orders receive
higher ratings**, while **Dining restaurants receive more offline
orders**. These findings can help Zomato develop targeted offers,
improve online ordering adoption, and better understand customer
preferences.

------------------------------------------------------------------------

# 🧠 Skills Demonstrated

Through this project, the following skills were practiced:

-   Data Loading
-   Data Cleaning
-   Data Type Conversion
-   Missing Value Checking
-   Exploratory Data Analysis
-   GroupBy Operations
-   Pivot Tables
-   Statistical Summary
-   Data Visualization
-   Business Insight Generation
-   Python Data Analysis

------------------------------------------------------------------------

# 👨‍💻 Author

**Niraj Kumar Maurya**

B.Tech --- Computer Science & Engineering

------------------------------------------------------------------------

## ⭐ Support

If you found this project useful, consider giving the repository a ⭐ on
GitHub.

**Happy Analyzing! 📊🐍**
