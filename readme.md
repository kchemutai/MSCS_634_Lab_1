# MSCS 634 Lab 1

Data Visualization, Data Preprocessing, and Statistical Analysis Using Python

Student Name: Kevin Chemutai  
Course: MSCS-634-B01: Advanced Big Data and Data Mining  
Date: March 14, 2026

---

## Lab Overview

This lab demonstrates how to perform data exploration, data visualization, data preprocessing, and statistical analysis using Python within a Jupyter Notebook environment. The objective is to understand how raw datasets can be analyzed and prepared for further data mining or machine learning tasks.

The lab uses a sample **sales dataset** containing information about product sales across different regions and dates.

---

## Dataset Description

The dataset contains the following columns:

| Column  | Description                              |
| ------- | ---------------------------------------- |
| Date    | Date of the sales transaction            |
| Product | Product category (Laptop, Phone, Tablet) |
| Region  | Sales region                             |
| Sales   | Sales value                              |

The dataset was loaded into a **Pandas DataFrame** for analysis.

---

## Data Visualization

Two visualizations were created to explore the dataset.

### 1. Line Plot – Sales Trend Over Time

A line plot was used to visualize sales trends across dates. The visualization shows how sales fluctuate over time and helps identify periods of higher or lower sales activity.

**Insight:**  
Sales vary across different dates, with higher sales observed on some days compared to others. This visualization helps identify trends and potential seasonal patterns in sales performance.

---

### 2. Bar Chart – Total Sales by Product

A bar chart was used to compare total sales across product categories.

**Insight:**  
The visualization shows that **Laptops generate the highest total sales**, followed by **Phones**, while **Tablets have the lowest total sales**. This type of chart is useful for identifying which products contribute the most to overall revenue.

---

## Data Preprocessing

Several data preprocessing techniques were applied to prepare the dataset for analysis.

### Handling Missing Values

Missing values were detected using the `isnull()` function. Artificial missing values were introduced to demonstrate preprocessing techniques and then replaced using the **mean value of the Sales column**.

### Outlier Detection

Outliers were detected using the **Interquartile Range (IQR) method**. Quartiles (Q1 and Q3) were calculated and the acceptable data range was determined using the IQR formula.

No significant outliers were detected in the dataset.

### Data Reduction

Data reduction was demonstrated through:

- **Sampling** – selecting a subset of the dataset
- **Dimension reduction** – removing less relevant columns

These techniques help reduce dataset size and complexity when working with large datasets.

### Data Scaling and Discretization

The **Min-Max scaling technique** was applied to normalize the Sales values. Discretization was also performed to categorize sales values into groups such as **Low, Medium, and High**.

These preprocessing techniques help improve the performance of machine learning algorithms.

---

## Statistical Analysis

Several statistical techniques were used to analyze the dataset.

### General Dataset Overview

The `.info()` and `.describe()` functions were used to summarize dataset characteristics including data types, counts, and summary statistics.

### Central Tendency Measures

The following central tendency measures were calculated for the Sales column:

- Minimum
- Maximum
- Mean
- Median
- Mode

These metrics describe the typical values in the dataset.

### Dispersion Measures

To understand data variability, the following dispersion measures were calculated:

- Range
- Quartiles
- Interquartile Range (IQR)
- Variance
- Standard Deviation

These measures indicate how spread out the sales values are.

### Correlation Analysis

A correlation matrix was generated to evaluate relationships between numerical variables in the dataset.

---

## Challenges and Observations

One challenge encountered during the lab was that the dataset initially contained **no missing values or outliers**. To demonstrate preprocessing techniques required by the lab instructions, artificial missing values were introduced and then handled using mean replacement.

Another observation was that the dataset contains only one numerical variable (`Sales`), which limits the complexity of correlation analysis. However, the exercise still demonstrates the methodology used in real-world data mining tasks.

---

## Conclusion

This lab demonstrates the importance of **data exploration, preprocessing, and statistical analysis** in preparing datasets for deeper analysis and machine learning. By applying visualization techniques, handling missing values, detecting outliers, reducing data complexity, and analyzing statistical properties, the dataset becomes more suitable for predictive modeling and decision-making processes.
