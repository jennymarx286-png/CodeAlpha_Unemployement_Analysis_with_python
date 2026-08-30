# Unemployment Analysis with Python

## Project Overview

This project performs an exploratory analysis of unemployment trends in India using Python and the **Unemployment in India** dataset.

The analysis focuses on understanding unemployment trends over time, comparing unemployment rates across different regions and between rural and urban areas, and examining the change in unemployment during the COVID-19 period.

## Objectives

* Analyze unemployment trends over time
* Compare average unemployment rates across regions
* Analyze unemployment differences between rural and urban areas
* Examine the impact of the COVID-19 period on unemployment
* Visualize key patterns and trends using Python

## Technologies Used

* **Python**
* **Pandas** – Data manipulation and analysis
* **Matplotlib** – Data visualization
* **Jupyter Notebook / Google Colab**

## Dataset

The project uses the dataset:

`Unemployment in India (2).csv`

The notebook performs data cleaning and exploratory analysis on columns including:

* `Date`
* `Region`
* `Area`
* `Frequency`
* `Estimated Unemployment Rate (%)`

The `Date` column is converted into a datetime format, column names are cleaned, and completely empty rows are removed.

## Analysis Performed

### 1. Data Exploration

The dataset is explored using:

* Dataset shape
* Column information
* Unique values
* Descriptive statistics
* Missing-value analysis

### 2. Monthly Unemployment Trend

The average unemployment rate is calculated for each date and visualized to identify changes in unemployment over time.

### 3. Regional Analysis

The project calculates the average unemployment rate for each region and visualizes the results using a horizontal bar chart.

### 4. Rural vs Urban Analysis

The average unemployment rate is compared between:

* Rural areas
* Urban areas

A bar chart is used to visualize the difference.

### 5. COVID-19 Period Analysis

The project specifically examines unemployment during the COVID-19 period from **March 2020 to June 2020**.

The change between March 2020 and April 2020 is calculated using the average unemployment rate.

## Key Findings

Based on the analysis:

* Unemployment increased sharply during **April and May 2020**.
* Unemployment rates varied significantly across different regions.
* Rural and urban areas showed differences in unemployment rates.
* The dataset shows a major change in unemployment during the COVID-19 period.

## Visualizations

The project includes visualizations for:

* Monthly unemployment rate trend
* Average unemployment rate by region
* Average unemployment rate for rural vs urban areas
* Unemployment rate during the COVID-19 period

## Project Structure

```text
Unemployment-Analysis/
│
├── Unemployement_Analysis_with_python.ipynb
├── Unemployment in India (2).csv
└── README.md
```

## How to Run

### Using Google Colab

1. Upload the `.ipynb` notebook to Google Colab.
2. Upload the required CSV dataset.
3. Run the notebook cells sequentially.
4. View the generated analysis and visualizations.

### Using Jupyter Notebook

Clone the repository:

```bash
git clone https://github.com/your-username/Unemployment-Analysis.git
```

Navigate to the project directory:

```bash
cd Unemployment-Analysis
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
Unemployement_Analysis_with_python.ipynb
```

## Learning Outcomes

This project demonstrates practical skills in:

* Data cleaning
* Exploratory Data Analysis (EDA)
* Handling missing values
* Date and time data processing
* Grouping and aggregation using Pandas
* Data visualization
* Trend analysis
* Comparative analysis

## Future Enhancements

* Perform correlation analysis between unemployment-related variables
* Add interactive visualizations
* Analyze additional economic indicators
* Build a predictive model for unemployment rates
* Develop a dashboard for unemployment analysis

## Author

**Jenny Marx**

B.Tech – Computer Science and Engineering

---

⭐ If you found this project useful, consider giving the repository a star.
