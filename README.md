# Pandas Data Analysis and Visualization Projects

## Project Overview

This project contains two Python programs based on Pandas, NumPy, and Matplotlib. It focuses on data cleaning, data manipulation, statistical analysis, and data visualization.

The project is divided into two parts:

1. **Q5.1 – End-to-End Sales Data Cleaning & Aggregation**
2. **Q5.2 – Multi-Chart Student Performance Report**

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- VS Code

## Libraries Installation

Install the required Python libraries using:

```bash
pip install pandas numpy matplotlib
```

---

# Q5.1: End-to-End Sales Data Cleaning & Aggregation

## Objective

To create and analyze a sales dataset using Pandas and perform data cleaning, duplicate removal, missing value handling, calculations, filtering, and grouping operations.

## Dataset Description

The dataset contains 18 original sales transactions with the following columns:

| Column Name | Description |
|---|---|
| Order_ID | Unique order identification |
| Date | Transaction date |
| Region | Sales region |
| Category | Product category |
| Product | Product name |
| Units_Sold | Number of units sold |
| Unit_Price | Price of one unit |
| Total_Sales | Total sales amount |

Two duplicate rows and intentional missing values are included in the original dataset.

## Operations Performed

1. Created a Pandas DataFrame containing sales transactions.
2. Added two duplicate records.
3. Removed duplicate rows using `drop_duplicates()`.
4. Handled missing numerical values using median.
5. Handled missing categorical values using mode.
6. Converted the Date column into datetime format.
7. Calculated Total_Sales using Series arithmetic and index alignment.
8. Filtered sales records using `loc[]`.
9. Selected records using `iloc[]`.
10. Generated region-wise summaries using `groupby()` and `agg()`.
11. Generated category-wise sales summaries.
12. Used `describe()` for statistical analysis.
13. Checked missing values using `isnull().sum()`.

## Formula

**Total Sales = Units Sold × Unit Price**

## Output File

`cleaned_sales.csv`

This file contains the cleaned sales dataset with calculated total sales.

---

# Q5.2: Multi-Chart Student Performance Report

## Objective

To analyze the academic performance of 25 students across five subjects and visualize the results using three different Matplotlib charts.

## Dataset Description

The dataset contains 25 students and five subjects:

- Python
- Java
- Maths
- English
- Science

## Operations Performed

1. Created a Pandas DataFrame containing 25 students.
2. Calculated total marks for each student.
3. Calculated the overall percentage.
4. Assigned grades using conditional statements.
5. Calculated subject-wise average marks.
6. Calculated grade distribution.
7. Generated three different charts.
8. Saved the charts as high-resolution PNG images.
9. Exported the complete student report into a CSV file.

## Grade Classification

| Percentage | Grade |
|---|---|
| 90–100 | A |
| 75–89.99 | B |
| 60–74.99 | C |
| 40–59.99 | D |
| Below 40 | F |

## Charts Generated

### 1. Bar Chart – Average Marks per Subject

Displays the average marks obtained in Python, Java, Maths, English, and Science.

Features:
- Subject-wise comparison
- Value labels
- Title and axis labels
- Legend and grid

File: `subject_average.png`

### 2. Pie Chart – Student Grade Distribution

Displays the percentage distribution of students in different grade categories.

Features:
- Grade-wise percentage
- Exploded largest slice
- Percentage labels
- Legend and title

File: `grade_distribution.png`

### 3. Histogram – Overall Percentage Distribution

Displays the frequency distribution of students according to their overall percentages.

Features:
- Percentage intervals
- Frequency distribution
- Title and axis labels
- Legend and grid

File: `percentage_histogram.png`

## Output Files

- `student_performance.csv`
- `subject_average.png`
- `grade_distribution.png`
- `percentage_histogram.png`

---

# Project Folder Structure

```text
Pandas_Data_Analysis/
│
├── Q5_1_Sales_Analysis.py
├── Q5_2_Student_Performance.py
│
├── cleaned_sales.csv
├── student_performance.csv
│
├── subject_average.png
├── grade_distribution.png
├── percentage_histogram.png
│
└── README.md
```

# How to Run the Project

### Step 1: Install Python

Install Python on your computer.

### Step 2: Install Required Libraries

```bash
pip install pandas numpy matplotlib
```

### Step 3: Open the Project

Open the project folder in VS Code.

### Step 4: Run Q5.1

```bash
python Q5_1_Sales_Analysis.py
```

### Step 5: Run Q5.2

```bash
python Q5_2_Student_Performance.py
```

### Step 6: Check Generated Files

After successful execution, the CSV reports and PNG charts will be saved in the project folder.

---

# Learning Outcomes

After completing this project, the following concepts were learned:

1. Working with Pandas Series and DataFrames.
2. Handling missing and duplicate data.
3. Performing data cleaning and preprocessing.
4. Using indexing and data alignment.
5. Performing grouping and aggregation operations.
6. Calculating statistical summaries.
7. Creating visualizations using Matplotlib.
8. Exporting data into CSV and PNG formats.
9. Analyzing sales and student performance data.

# Conclusion

This project demonstrates the practical application of Python libraries such as Pandas, NumPy, and Matplotlib for data analysis and visualization.

The first program focuses on cleaning and analyzing sales transactions, while the second program evaluates student performance and represents the results through different charts.

Overall, this project improves understanding of data preprocessing, statistical operations, data aggregation, and graphical representation of information.

---

**Project Type:** Python Data Analysis  
**Topics:** Pandas, NumPy, Data Cleaning, Data Aggregation, Matplotlib  
**IDE:** Visual Studio Code
```

**GitHub par upload karte waqt:** `README.md` naam se file save karna aur dono Python programs ko diye gaye folder structure ke according rakhna.
