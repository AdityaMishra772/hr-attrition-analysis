HR Attrition Analysis

Excel-based analysis of IBM's HR employee attrition dataset — PivotTables and charts identifying which departments, roles, and factors (like overtime) drive employee turnover.

📊 Overview

This project analyzes employee attrition across a company of 1,470 employees to answer a core business question: where and why are we losing employees? The analysis breaks attrition down by department, overtime status, and job role to identify the highest-risk groups.

🛠️ Tools Used


Excel — Data cleaning, PivotTables, PivotCharts


🧹 Data Cleaning


Removed 3 constant-value columns with no analytical value (EmployeeCount, Over18, StandardHours)
Verified no duplicate records or missing values
Converted data range into a structured Excel Table for easier analysis


🔍 Key Insights

1. Attrition is concentrated in Sales and HR
Sales (20.6%) and HR (19.0%) have notably higher attrition than Research & Development (13.8%), despite R&D being the largest department by far.

2. Overtime is the strongest predictor of attrition
Employees who work overtime are nearly 3x more likely to leave (30.5%) than those who don't (10.4%) — the single largest gap found in the dataset.

3. Sales Representatives are the highest-risk role
Nearly 2 in 5 Sales Representatives leave (39.8%) — more than double any other role, and over 15x higher than Research Directors (2.5%). Attrition risk clearly increases in junior, front-line, high-workload positions.

📄 Full write-up with tables and takeaways: Insights.pdf

📁 Files

FileDescriptionWA_Fn-UseC_-HR-Employee-Attrition.csv.xlsxCleaned dataset with PivotTables and chartsInsights.pdfFull written analysis and findings

📈 Dataset

IBM HR Analytics Employee Attrition & Performance (Kaggle)
