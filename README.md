# 👥 HR Analytics Project (Excel)

An end-to-end **HR Analytics project built in Microsoft Excel**. It covers data cleaning, lookups, calculated columns, logic-based flags, pivot tables, an interactive dashboard and HR recommendations for a workforce of **20,000 employees**.

---

## 📌 Project Overview

HR teams need clear answers about their workforce: how salaries compare across departments, who is performing well, how attendance affects performance, and who is eligible for a bonus. This project takes raw employee data, cleans it, enriches it with manager and city-bonus information, and turns it into pivot tables and a dashboard that support HR decisions.

**Key questions answered:**
- What is the overall salary level, and how does it differ across departments?
- How do performance and attendance vary by department and city?
- Which employees are eligible for a bonus?
- Which employees need attention because of low performance or attendance?
- Does higher salary or higher attendance lead to better performance?
- How has hiring changed over the years?

---

## 📂 Workbook Structure

The Excel file (`HR_Analytics_Project_Dataset_-_G_Chandra_Shekar.xlsm`) has **11 sheets**:

| Sheet | Description |
|-------|-------------|
| **Employees Raw** | Original raw data for 20,000 employees |
| **Managers** | Manager lookup table (Manager ID, name, department, department head) |
| **Employees_Clean** | Cleaned data with all calculated and logic-based columns |
| **City_Bonus** | City-wise bonus percentage lookup (10 cities) |
| **Department Table** | Department names mapped to short codes |
| **Pivot Tables** | All pivot table analysis (department, city, hiring trend, etc.) |
| **Dashboard_Charts** | Pivot tables and charts that feed the dashboard |
| **Dashboard** | Final interactive dashboard with slicers |
| **Proess Steps** | Step-by-step list of the work done, from start to end |
| **Documentation** | Question-wise solutions with the functions and logic used |
| **Key_HR_Findings** | Key insights, recommendations and viva preparation notes |

---

## 🗃️ Dataset Description

**Raw columns:** Employee_ID, Employee_Name, Gender, Department, Designation, City, Manager_ID, Date_of_Birth, Joining_Date, Basic_Salary, Attendance_Percentage, Performance_Score

**Columns created during the project:**

| Category | Columns |
|----------|---------|
| **Name cleaning** | First_Name, Last_Name, Clean_Names |
| **Lookups** | Bonus_Percentage, Manager_Name, Department_Short_Code, Department_Head |
| **Salary** | Total_Salary, Bonus_Contribution, Salary_Band, High_Salary_Flag |
| **Time-based** | Age, Experience, Experience_Level, Joining_Year, Service_Days, Recent_Joiner |
| **Performance** | Performance_Category, High_Low_Performer, Attendance_Band |
| **Business logic** | Bonus_Eligibility, Attention_Status, Attention_Count |
| **Validation** | Employee_ID_Check, Data_Quality_Check, Manager_Validation |

---

## 🛠️ Work Done (Methodology)

**1. Data Cleaning & Preparation**
- Fixed duplicate Employee IDs and made them unique
- Removed extra spaces with `TRIM` and standardized text with `PROPER`
- Removed hidden characters with `CLEAN`
- Split names into First Name and Last Name using `LEFT` and Text to Columns
- Handled missing values with `IF` and `IFERROR`
- Checked for duplicate full records and verified data types

**2. Lookups & Data Addition**
- Added city-wise bonus percentage using `VLOOKUP` with `IFERROR`
- Added manager name and department head from the Managers sheet
- Built a department mapping table for standardization

**3. Calculated & Logic-Based Columns**
- Total Salary = Basic Salary + Bonus
- Age and Experience with `DATEDIF`
- Performance Category, Bonus Eligibility, High/Low Performer, Experience Level
- Attention Flag (based on attendance and performance)
- High Salary Flag (above 80K), Recent Joiner

**3. Pivot Tables & Dashboard**
- Department salary analysis and comparison against the company average
- Department performance analysis (count, salary, performance, attendance)
- City-wise analysis
- Hiring trend by joining year
- Bonus eligibility and performance category summaries
- Dashboard with charts and slicers (Department, Gender and more)

---

## 🔍 Key Insights

- 👥 The organization has **20,000 employees** across **8 departments** and **10 cities**.
- ⭐ The average performance score is about **76**, which falls in the *Good* category.
- 📅 The average attendance is **86.84%**, which shows strong employee presence.
- 🔗 Employees with higher attendance tend to have better performance scores.
- 💸 Salary is **not strongly linked** to performance, which points to gaps in the compensation structure.
- 🎁 About **65%** of employees are eligible for a bonus and **35%** are not.
- ⚠️ About **9,653 employees (~48%)** need attention because of performance or attendance.
- 🏢 **HR** has the largest headcount (2,633) and the highest average total salary (~69.9K), while **IT** has the lowest average salary (~67.7K).
- 📊 Department-level differences in performance and attendance are small, so the issues are spread across the whole company rather than in one department.

---

## 💡 HR Recommendations

1. **Improve employee performance:** run training and improvement programs for low performers.
2. **Strengthen attendance policies:** introduce incentives and monitoring.
3. **Revise the bonus system:** make bonus criteria fair and tied to performance.
4. **Focus on weak areas:** find low-performing departments or cities and take corrective action.
5. **Use data-driven decisions:** use dashboards and analytics regularly.

---

## 🧰 Tools & Skills Used

- **Microsoft Excel** (macro-enabled workbook, `.xlsm`)
- **Excel Functions:** VLOOKUP, IF, IFERROR, DATEDIF, TRIM, PROPER, CLEAN, LEFT, TODAY
- **Pivot Tables, Pivot Charts & Slicers**
- **Data Cleaning, Data Validation & Data Quality Checks**
- **Dashboard Design & Business Insight Writing**

---

## 🚀 How to Use This Project

1. Download or clone this repository.
2. Open `HR_Analytics_Project_Dataset_-_G_Chandra_Shekar.xlsm` in Microsoft Excel.
3. Go to the **Dashboard** sheet and use the slicers to explore the data.
4. To update the analysis with new data, refresh all pivot tables (**Data → Refresh All**).
5. Read the **Documentation** and **Key_HR_Findings** sheets for the logic behind each answer.

> If Excel shows a macro security warning, click **Enable Content**.

---

## 👤 Author

**G. Chandra Shekar**
Aspiring Data Analyst | Excel • SQL • Power BI


---

⭐ If you found this project useful, consider giving it a star!
