# 📊 Data Cleaning & Preprocessing Project

## Objective
The objective of this project is to clean and preprocess raw internship application data to ensure accuracy, consistency, and usability for analysis.

---

## Dataset
A synthetic dataset of 130 internship applications was created to simulate real-world data challenges.

### Features included:
- Name  
- Age  
- Gender  
- Education  
- Skills  
- Experience (Years)  
- GPA  
- Applied Role  

The dataset intentionally contained:
- Missing values  
- Duplicate records  
- Inconsistent formatting  
- Outliers (invalid GPA values)

---

## Data Cleaning Process

### 🔹 1. Handling Missing Values
- Missing values in **Age** were filled using the mean  
- Missing values in **Education** were filled using the mode  

### 🔹 2. Removing Duplicates
- Duplicate records were identified and removed to ensure data integrity  

### 🔹 3. Handling Outliers
- Invalid GPA values (greater than 4.0) were removed  

### 🔹 4. Data Standardization
- Converted categorical values (Gender, Skills, Role, Education) to lowercase  
- Ensured consistent formatting across all columns  

---

## Feature Engineering
A new feature **Skill_Count** was created to represent the number of skills listed by each applicant.

---

## Data Visualization
Basic visualizations were created to understand:
- Distribution of applications per role  
- GPA distribution  

---

## Tools & Technologies
- Python  
- Pandas  
- NumPy  
- Matplotlib  

---

## Project Files
- `internship_raw_data.csv` → Raw dataset  
- `cleaned_internship_data.csv` → Cleaned dataset  
- `Data_Cleaning_&_Preprocessing.ipynb` → Complete project workflow  

---

## Outcome
The dataset was successfully cleaned and transformed into a structured format, making it ready for further analysis and machine learning tasks.

---

## Key Learnings
- Importance of data cleaning in analytics  
- Handling missing and inconsistent data  
- Data preprocessing techniques  
- Feature engineering basics  
- Preparing real-world datasets for analysis  
