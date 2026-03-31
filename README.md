# Student Performance Analysis — Data Exploration, Visualization & Machine Learning

## Overview

In this assignment, I analyzed a dataset of student performance to understand how different factors like subject scores, attendance, and study hours affect whether a student passes or fails. The project includes data exploration, visualizations, and building a simple machine learning model.

The assignment is divided into four main tasks:

1. Data exploration using Pandas
2. Data visualization using Matplotlib
3. Data visualization using Seaborn
4. Machine learning using scikit-learn

---

## Dataset

The dataset used in this project is **students.csv**, which contains information about 15 students and their academic performance.

Columns in the dataset:

* name — Student name
* math — Math score
* science — Science score
* english — English score
* history — History score
* pe — Physical Education score
* attendance_pct — Attendance percentage
* study_hours_per_day — Study hours per day
* passed — Pass (1) or Fail (0)

---

## Task 1 — Data Exploration (Pandas)

In this step, I explored the dataset to understand its structure and key statistics.

What I did:

* Loaded the dataset using pandas
* Displayed the first 5 rows
* Checked dataset shape and data types
* Viewed summary statistics for numeric columns
* Counted how many students passed and failed
* Calculated average scores for passing and failing students
* Found the student with the highest overall average score

---

## Task 2 — Data Visualization (Matplotlib)

I created different plots to better understand the data and see patterns.

Plots included:

* Bar chart showing average score for each subject
* Histogram showing distribution of math scores
* Scatter plot showing study hours vs average score
* Box plot comparing attendance of passing and failing students
* Line plot showing math and science scores for each student

These visualizations helped show that students who study more and have higher attendance generally perform better.

---

## Task 3 — Data Visualization (Seaborn)

In this section, I used Seaborn to create more advanced and cleaner visualizations.

Plots created:

* Bar plots comparing average math and science scores between pass and fail students
* Scatter plot showing attendance vs average score with regression lines

### Matplotlib vs Seaborn

Seaborn was easier to use for grouped visualizations and required less code. Matplotlib gave more control but needed more manual setup. Overall, Seaborn made it quicker to create clear visualizations.

---

## Task 4 — Machine Learning (scikit-learn)

In this part, I built a model to predict whether a student will pass or fail.

Steps followed:

* Selected features such as subject scores, attendance, and study hours
* Split the dataset into training and testing data
* Scaled the features using StandardScaler
* Trained a Logistic Regression model
* Evaluated training and test accuracy
* Compared predicted results with actual results
* Analyzed feature importance using model coefficients
* Predicted the result for a new student

---

## Project Files

This repository contains the following files:

* students.csv
* part4_visualization_ml.ipynb
* plot1_bar.png
* plot2_histogram.png
* plot3_scatter.png
* plot4_box.png
* plot5_line.png
* plot6_seaborn_bar.png
* plot7_seaborn_scatter.png

---

## How to Run the Project

1. Clone or download the repository
2. Open the notebook in Jupyter Notebook or VS Code
3. Run all the cells step by step

Required libraries:

* pandas
* matplotlib
* seaborn
* scikit-learn

Install using:

pip install pandas matplotlib seaborn scikit-learn

---

## Conclusion

From this analysis, I observed that students with higher study hours and better attendance were more likely to pass. The machine learning model also showed that these factors play an important role in predicting student performance. This assignment helped me understand the complete workflow of data analysis and basic machine learning.
