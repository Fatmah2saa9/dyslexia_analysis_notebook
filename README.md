# Dyslexia Data Analysis using SQL

This project presents a complete SQL-based data analysis pipeline for evaluating **dyslexia in students**, their **reading performance**, and the **effectiveness of intervention programs**.


## Project Structure

The project includes:

- Creation of normalized tables for:
  - `students`
  - `reading_assessments`
  - `interventions`
  - `student_interventions`
  - `academic_performance`
- Realistic sample data for testing
- A series of analytical SQL queries to extract insights and validate prediction rules


## Key Objectives

- Understand the **prevalence and severity** of dyslexia among students
- Analyze the **impact of educational interventions** on reading skills
- Measure **academic performance differences** across severity levels
- Build **rule-based predictive logic** to identify at-risk students early


## Datasets

1. **`students`**  
   Basic demographic and diagnostic data

2. **`reading_assessments`**  
   Pre- and post-intervention reading skill assessments

3. **`interventions`**  
   Details about dyslexia intervention programs

4. **`student_interventions`**  
   Links students to the intervention programs they received

5. **`academic_performance`**  
   Quarterly academic scores and ratings per subject



##  SQL Analyses

###  Key Performance Indicators (KPIs)

- Total students
- Dyslexia prevalence rate
- Average reading speed improvement
- Program completion rate
- Cost per student

###  Effectiveness of Interventions

- Average improvement in reading speed and composite scores per intervention
- Attendance and completion status

### Academic Outcomes

- GPA and test scores by dyslexia severity
- Distribution across performance levels

### At-Risk Prediction Model

- Rule-based logic for early dyslexia risk prediction using:
  - Reading speed
  - Phonemic awareness
  - Accuracy
  - Language and SES
  - Age vs. grade level

- Model validation metrics:
  - Accuracy
  - Sensitivity
  - Specificity


##  Technologies Used

- SQL (Standard ANSI + Databricks Compatible)
- Databricks SQL Workspace *(recommended for visualizations and performance)*
- Features Used:
  - CTEs
  - Window Functions
  - JOINs
  - Aggregates
  - UNIONs


##  Notes

- All data is **synthetic** and used for **academic/demonstration** purposes only
- Designed for **reproducibility** and **educational insight**


## Author

Created by **Fatimah Albaqami**  
As part of an educational **data analytics** initiative.
