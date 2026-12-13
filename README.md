# HR Analytics and Data Visualization Dashboard

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-008080?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![HR Analytics](https://img.shields.io/badge/HR%20Analytics-6A5ACD?style=for-the-badge)

## Project Overview

This project presents a Human Resources (HR) analytics and data visualization dashboard developed using Python.

Using the IBM HR Analytics dataset, the project investigates employee attrition, departmental workforce patterns, compensation distributions, and relationships between employee demographics and monthly income.

The analytical framework combines exploratory data analysis (EDA), statistical visualization, and dashboard development to transform employee data into meaningful business insights that support workforce planning, compensation analysis, and employee retention strategies.

## Project Objectives

- Analyze employee attrition patterns.
- Compare employee departures across organizational departments.
- Investigate salary distributions across different job roles.
- Examine the relationship between employee age and monthly income.
- Explore compensation patterns in relation to attrition status.
- Develop a consolidated executive-level HR analytics dashboard.
- Support data-driven human resource decision-making.

## Dataset Description

The project utilizes the IBM HR Analytics dataset, available in the repository as `HR_Analytics.csv`.

The dataset contains employee-related information that supports workforce, compensation, and attrition analysis.

### Key Variables

| Variable | Description |
|---|---|
| Attrition | Whether an employee has left the organization |
| Department | Employee's organizational department |
| JobRole | Employee's professional role |
| MonthlyIncome | Recorded monthly employee income |
| Age | Employee's age |

[View HR Analytics Dataset](HR_Analytics.csv)

## Tools and Technologies

| Technology | Application |
|---|---|
| Python | Data processing and analytical programming |
| Pandas | Data manipulation and aggregation |
| Matplotlib | Chart development and dashboard creation |
| Seaborn | Statistical data visualization |
| Jupyter Notebook | Interactive analysis and documentation |
| Git and GitHub | Version control and project publication |

## Analytical Methodology

The project follows a structured data analytics workflow:

1. Import required Python libraries.
2. Load the HR Analytics dataset.
3. Explore relevant workforce attributes.
4. Analyze employee attrition patterns.
5. Compare departmental attrition.
6. Examine compensation distributions.
7. Investigate relationships between employee characteristics.
8. Develop statistical visualizations.
9. Consolidate visualizations into an executive dashboard.
10. Interpret findings and develop business recommendations.

## Dashboard Components

### 1. Employee Attrition Distribution

**Visualization:** Count Plot

This visualization examines the distribution of employees who remained with or left the organization.

**Analytical Objectives:**

- Understand the overall employee attrition profile.
- Evaluate workforce retention patterns.
- Establish a baseline for employee retention analysis.

### 2. Employee Attrition by Department

**Visualization:** Grouped Count Plot

This analysis compares employee attrition across three organizational departments:

- Sales
- Research and Development
- Human Resources

**Analytical Objectives:**

- Compare employee departure counts across departments.
- Identify departments requiring further retention analysis.
- Support departmental workforce planning.

Departmental workforce sizes should be considered when interpreting attrition counts, as absolute employee departures do not necessarily represent departmental attrition rates.

### 3. Monthly Income Distribution by Job Role

**Visualization:** Box Plot

This visualization examines monthly income distributions across different professional roles.

The analysis considers:

- Median monthly income
- Salary variability
- Income distribution
- Interquartile ranges
- Potential income outliers

**Analytical Objectives:**

- Evaluate compensation structures.
- Investigate salary differences across job roles.
- Support compensation benchmarking.
- Identify variations in employee income.

### 4. Relationship Between Age and Monthly Income

**Visualization:** Scatter Plot

This analysis explores the relationship between employee age and monthly income, with observations categorized by attrition status.

**Analytical Objectives:**

- Investigate compensation patterns across age groups.
- Explore differences between retained and departed employees.
- Identify demographic and financial relationships.
- Support further statistical investigation.

## Executive Dashboard

The final dashboard consolidates four complementary visualizations into a single analytical report, providing an organized overview of employee attrition and compensation characteristics.

| Dashboard Component | Analytical Focus |
|---|---|
| Employee Attrition | Workforce retention profile |
| Departmental Attrition | Department-level employee departures |
| Monthly Income by Job Role | Compensation distribution |
| Age and Monthly Income | Employee demographic and financial relationships |

[View Complete HR Analytics Dashboard](dashboard.ipynb)

## Business Applications

The analytical framework demonstrates practical applications in the following areas:

- Human Resources Analytics
- Employee Retention Analysis
- Workforce Planning
- Compensation Analysis
- Organizational Performance Monitoring
- Business Intelligence
- Executive Reporting
- Data-Driven Decision-Making

## Business Recommendations

The analytical framework can support further investigation and strategic planning in several areas:

- Develop department-specific employee retention strategies.
- Monitor attrition rates alongside departmental workforce sizes.
- Evaluate compensation structures across professional roles.
- Investigate relationships between compensation and employee departures.
- Strengthen workforce planning through regular analytical reporting.
- Incorporate additional employee satisfaction and workplace indicators.
- Develop evidence-based strategies for improving employee engagement.

These recommendations represent potential applications of the analysis rather than independently validated organizational policy outcomes.

## Repository Structure

```text
HR-analytics-dashboard/
├── dashboard.ipynb
├── HR_Analytics.csv
└── README.md
```

| File | Description |
|---|---|
| `dashboard.ipynb` | Python analysis, statistical visualizations, and consolidated dashboard |
| `HR_Analytics.csv` | Employee dataset used for analysis |
| `README.md` | Project documentation |

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/sunbalsharif52/HR-analytics-dashboard.git
```

### 2. Navigate to the Project Directory

```bash
cd HR-analytics-dashboard
```

### 3. Install Required Libraries

```bash
python -m pip install pandas matplotlib seaborn notebook ipykernel
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Execute the Analysis

Open `dashboard.ipynb` and execute all notebook cells sequentially to reproduce the analysis and visualizations.

Ensure that `HR_Analytics.csv` is located in the same directory as the notebook.

Alternatively, the notebook can be opened directly in Visual Studio Code using the Python and Jupyter extensions.

## Project Limitations

- The analysis is primarily descriptive and exploratory rather than causal.
- Visual relationships do not establish statistical significance or causation.
- Absolute employee departure counts may be influenced by differences in departmental workforce sizes.
- Employee age is not a direct measure of professional experience.
- Attrition may be influenced by additional socioeconomic and organizational factors.
- The dashboard is a static analytical report rather than a real-time interactive business intelligence system.

## Future Enhancements

- Calculate departmental and job-role-specific attrition rates.
- Develop additional HR key performance indicators.
- Conduct correlation analysis and statistical hypothesis testing.
- Implement logistic regression for employee attrition prediction.
- Compare alternative machine learning classification models.
- Evaluate predictive performance using accuracy, precision, recall, and F1-score.
- Develop interactive dashboards using Power BI or Tableau.
- Extend the analysis to employee satisfaction and workplace engagement.
- Develop automated workforce analytics reporting.

## Skills Demonstrated

- Python Programming
- Data Analytics
- Exploratory Data Analysis
- Human Resources Analytics
- Statistical Data Visualization
- Dashboard Development
- Employee Attrition Analysis
- Compensation Analysis
- Business Intelligence
- Data Storytelling
- Analytical Reporting
- Git and GitHub

## Dataset Acknowledgement

This project utilizes the IBM HR Analytics dataset for educational and analytical purposes.

## Author

**Sunbal Sharif**

Economics | Data Analytics | Business Intelligence | Machine Learning

Focused on applying economic reasoning, statistical methods, and computational tools to real-world business challenges and evidence-based decision-making.

- **GitHub:** [sunbalsharif52](https://github.com/sunbalsharif52)
- **LinkedIn:** [Sunbal Sharif](https://www.linkedin.com/in/sunbal-sharif)

---

*Transforming workforce data into meaningful business insights through Python, statistical visualization, and analytical thinking.*
