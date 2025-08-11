# Student Performance Data Analysis

This repository contains a Python project analyzing student performance data using **Pandas**, **Matplotlib**, and **Seaborn**. The project demonstrates basic data analysis and visualization techniques applied to a dataset containing student demographic information and test scores.

---

## Dataset Description

The dataset contains information about students’ performance in math, reading, and writing tests along with demographic details such as:

- Gender
- Race/Ethnicity
- Parental level of education
- Lunch type (standard or free/reduced)
- Test preparation course status

The dataset includes 1000 records with the following columns:

| Column                    | Description                         |
|---------------------------|-----------------------------------|
| gender                    | Student's gender                  |
| race/ethnicity            | Student’s race/ethnicity group    |
| parental level of education| Parent's highest education level  |
| lunch                     | Type of lunch received            |
| test preparation course   | Status of test preparation course |
| math score                | Score in math test (0-100)        |
| reading score             | Score in reading test (0-100)     |
| writing score             | Score in writing test (0-100)     |

---

## Project Objective

- Load and explore the student performance dataset
- Perform basic data aggregation using `groupby()`
- Visualize insights using bar charts, boxplots, and heatmaps
- Understand the impact of demographic factors and test preparation on student scores

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/jessica-murare/student-performance-analysis.git
