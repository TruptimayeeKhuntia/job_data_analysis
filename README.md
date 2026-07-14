# Job Data Analysis using Python

## Project Description

This project performs exploratory data analysis (EDA) on the **Data Jobs Dataset** from Hugging Face (`lukebarousse/data_jobs`). The analysis focuses on job market trends, salary insights, and job role comparisons using Python, Pandas, NumPy, and Matplotlib.

The project answers important business questions such as:

* Which country offers the highest average salary?
* Which company posts the most job openings?
* How do mean and median salaries differ across job roles?
* How are salaries distributed among Data Analysts, Data Scientists, and Data Engineers?

The results are visualized using graphs and statistical analysis to better understand the global data job market.

---

## Features

### 1. Highest Average Salary by Country

* Groups job data by country.
* Calculates the average yearly salary.
* Identifies the country with the highest average salary.

### 2. Company with Most Job Postings

* Counts job postings by company.
* Determines which company has posted the highest number of jobs.

### 3. Mean vs Median Salary Comparison

* Groups data by job role.
* Computes both mean and median salaries.
* Helps identify the effect of salary outliers.

### 4. Salary Distribution Analysis

* Filters data for:

  * Data Analyst
  * Data Scientist
  * Data Engineer
* Creates histograms to compare salary distributions.
* Analyzes spread, central tendency, and potential outliers.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Hugging Face Datasets

---

## Dataset

Dataset Source:

`lukebarousse/data_jobs`

The dataset contains information about:

* Job titles
* Company names
* Job locations
* Salaries
* Employment types
* Remote work options

---

## How to Run

### Step 1: Install Required Libraries

```bash
pip install pandas numpy matplotlib datasets
```

### Step 2: Clone the Repository

```bash
git clone https://github.com/your-username/job-data-analysis.git
cd job-data-analysis
```

### Step 3: Run the Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
Job_data_analysis.ipynb
```

Run all cells sequentially.

---

## Project Structure

```text
Job_Data_Analysis/
│
├── Job_data_analysis.ipynb
├── README.md
└── requirements.txt
```

---

## Sample Input

Dataset Record Example:

```text
Job Title: Data Analyst
Company: ABC Corp
Country: United States
Salary: 85000
```

---

## Sample Output

### Q1: Highest Average Salary Country

```text
United States has the highest salary
```

### Q2: Company with Most Job Posts

```text
XYZ Company has posted the most jobs.
```

### Q3: Mean vs Median Salary Comparison

| Job Role       | Mean Salary | Median Salary |
| -------------- | ----------- | ------------- |
| Data Analyst   | 95,000      | 90,000        |
| Data Scientist | 125,000     | 120,000       |
| Data Engineer  | 115,000     | 110,000       |

### Q4: Salary Distribution Histogram

```text
Histogram comparing:
- Data Analyst Salaries
- Data Scientist Salaries
- Data Engineer Salaries
```
### The histogram helps visualize:
* Salary range
* Average salary trends
* Presence of outliers
* Distribution spread

## Learning Outcomes

By completing this project, you will learn:
* Data loading and preprocessing
* GroupBy operations in Pandas
* Statistical analysis using mean and median
* Data visualization with Matplotlib
* Exploratory Data Analysis (EDA)
* Working with real-world datasets
  
## Future Improvements
* Add salary trend analysis by year.
* Create interactive dashboards using Plotly.
* Compare remote vs onsite salaries.
* Analyze skills associated with high-paying jobs.
* Build predictive salary models using Machine Learning.
  
## Author

**Trupti**
MCA Student 
Data Analytics & Python Enthusiast

