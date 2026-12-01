# Titanic Dataset – Data Cleaning and Exploratory Data Analysis

## Project Overview
This project focuses on cleaning and analyzing the Titanic passenger dataset to discover patterns related to passenger survival.

## Objectives
- Inspect and understand the dataset.
- Handle missing values.
- Remove unnecessary columns and duplicate records.
- Analyze passenger survival patterns.
- Create meaningful data visualizations.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset
Titanic dataset from the Kaggle Titanic competition.

- Original records: 891
- Original columns: 12
- Cleaned columns: 11
- Missing values after cleaning: 0

## Data Cleaning
- Filled missing Age values using the median (28).
- Filled missing Embarked values using the mode (S).
- Removed the Cabin column because it contained many missing values.
- Checked for duplicate records.

## Exploratory Data Analysis
Analyzed eight questions:
1. How many passengers survived?
2. Did gender affect survival?
3. Did passenger class affect survival?
4. What was the age distribution?
5. Did ticket fare differ by survival status?
6. Was there a relationship between age and fare?
7. Which numerical features were correlated?
8. Did embarkation port relate to survival?

## Key Findings
- 342 passengers survived, while 549 died.
- Female survival rate: 74.20%.
- Male survival rate: 18.89%.
- First-class survival rate: 62.96%.
- Cherbourg had the highest survival rate at 55.36%.

## Project Structure
```text
Project_06_Titanic_EDA/
│
├── data/
│   ├── raw/
│   │   └── train.csv
│   └── cleaned/
│       └── cleaned_titanic.csv
│
├── notebooks/
│   └── eda.ipynb
│
├── visualizations/
│   ├── survival_count.png
│   ├── survival_by_gender.png
│   ├── survival_by_class.png
│   ├── age_distribution.png
│   ├── fare_vs_survival.png
│   ├── age_vs_fare.png
│   ├── correlation_heatmap.png
│   └── survival_by_port.png
│
├── requirements.txt
└── README.md
```

## Conclusion
This project provided practical experience in data cleaning, exploratory data analysis, statistical analysis, and data visualization using Python.

It demonstrated how data analysis can uncover patterns and relationships in real-world datasets.