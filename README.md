✅ Employee Attrition Analysis (EDA using Python)
📌 Project Overview

Employee attrition is a major challenge for organizations, leading to increased hiring costs and productivity loss.
This project performs Exploratory Data Analysis (EDA) on employee data to understand the key factors influencing employee turnover.

Using Python and data visualization techniques, this analysis identifies patterns related to salary, department, job role, and overtime that impact attrition.

📊 Objectives

The main objectives of this project are:

- Analyze employee attrition trends

- Identify departments and job roles with high turnover

- Understand the impact of salary and overtime on attrition

- Explore relationships between employee characteristics and attrition

- Provide data-driven insights for HR decision-making

🗂 Dataset

Source: Employee Attrition Dataset (HR Analytics)

Records: 1,473 employees

Features: 38 columns

Key Columns:

- EmployeeID

- Age

- Department

- JobRole

- MonthlyIncome

- OverTime

- Attrition

- YearsAtCompany

- JobSatisfaction

🛠 Tools & Technologies

The following tools were used in this project:

- Python – Data analysis and visualization

- Pandas – Data manipulation and preprocessing

- NumPy – Numerical operations (used internally by Pandas)

- Matplotlib – Data visualization

- Seaborn – Statistical data visualization

- Jupyter Notebook – Interactive coding environment (used inside VS Code)

📁 Project Structure

Employee_Attrition_Project/
│
├── eda_attrition.ipynb          # Jupyter Notebook with analysis
├── Employee_Attrition_Dataset.csv   # Dataset
├── images/                      # Saved charts 
├── README.md                    # Project documentation


🔍 Methodology

The project follows these steps:

1️⃣ Data Loading

- Imported dataset using Pandas

- Checked dataset shape and structure

2️⃣ Data Cleaning

- Checked for missing values

- Verified duplicate records

- Ensured data consistency

3️⃣ Exploratory Data Analysis

- Descriptive statistics using df.describe()

- Attrition distribution analysis

- Department-wise and role-wise analysis

- Income and overtime impact study

4️⃣ Data Visualization

- Bar charts for attrition counts

- Boxplots for income comparison

- Department-wise and role-wise comparisons

5️⃣ Insights & Interpretation

- Interpreted results to identify business insights


📈 Key Insights

From the analysis, the following insights were identified:

-🔹 Attrition Distribution

- Around 16% of employees left the organization

- Majority of employees stayed

-🔹 Income vs Attrition

- Employees with lower monthly income show higher attrition

- Higher-income employees tend to stay longer

-🔹 Department Analysis

- Research & Development has the highest number of employees

- It also shows the highest attrition count

- Sales department shows relatively high attrition rate

- Human Resources has the lowest attrition

-🔹 Job Role Analysis

- Sales Representatives have a high attrition rate

- Laboratory Technicians show moderate attrition

- Manufacturing Directors and Research Directors have low attrition

- Technical and sales-related roles show higher turnover

-🔹 Overtime Impact

- Employees working overtime are more likely to leave

- Overtime is a major contributor to attrition

📊 Sample Visualizations

The project includes:

- Attrition Count Plot

- Attrition vs Monthly Income (Boxplot)

- Attrition by Department

- Attrition by Job Role

These visualizations help in understanding employee behavior and trends.

🚀 How to Run the Project
Prerequisites

- Install required libraries:

     pip install pandas numpy matplotlib seaborn
- Steps

1. Clone the repository:

    git clone <your-repo-link>

2. Open the project folder:

    cd Employee_Attrition_Project

3. Launch Jupyter Notebook:

    jupyter notebook

    OR open eda_attrition.ipynb in VS Code.

Run all cells to see the analysis.

📌 Future Improvements

This project can be extended by:

- Building machine learning models for attrition prediction

- Feature engineering

- Creating interactive dashboards (Power BI / Tableau)

- Adding time-series analysis

- Deploying as a web application

📄 Conclusion

This project demonstrates how Exploratory Data Analysis can be used to understand employee attrition patterns.
The insights gained can help HR teams improve retention strategies and optimize workforce management.

👤 Author

Jeya Sureka S
Aspiring Data Analyst
GitHub: https://github.com/jeyasureka17
