# HR Analytics Dashboard (Power BI)

## Project Objective
An interactive **Power BI HR Analytics Dashboard** built to analyze employee attrition trends across departments, age groups, education fields, salary slabs, and job roles. The goal is to help HR teams identify high-risk attrition segments and improve retention strategies.

## Project Structure
- `Dataset/HR_Analytics.csv`: Raw dataset containing 1,416 employee records.
- `Dax/measures.dax`: Key DAX measures used for KPI calculations.
- `Images/`: Screenshots of the dashboard overview, data table, and model view.
- `HR_ANALYTICS_DASHBOARD.pbix`: Complete Power BI dashboard file with slicers and visuals.
- `Readme.md`: Project overview, insights, and usage instructions.

## Key Metrics (KPIs)
- **Total Employees:** 1,416
- **Attrition Rate:** 16.17%
- **Attrition Count:** 229
- **Average Employee Age:** 36.92 years
- **Average Monthly Salary:** 6.52K
- **Average Years at Company:** 7.04 years

## Key Insights from the Dashboard
1. **Salary Slab Impact:** Employees earning **Up to 5K** account for the highest attrition (**158 out of 229**), compared to only **5** employees in the **15K+** slab.
2. **Age Group Trend:** The **26–35 age group** drives nearly half of total attrition (**111 employees**).
3. **Department Breakdown:** **Research & Development** has the highest attrition count (**127**), followed by **Sales (90)** and **Human Resources (12)**.
4. **Education Field:** Employees from **Life Sciences (38%)** and **Medical (25%)** backgrounds make up the majority of attrition.
5. **Job Role:** **Laboratory Technicians** have the highest attrition count (**60**) in the matrix breakdown.

## Dashboard Preview
### Overview
![HR Analytics Dashboard](Images/dashboard_overview.png)
Insight: Shows overall attrition rate of 16.17% (229 employees) driven mainly by the 26–35 age group and salaries up to 5K.

### Data Model & Table View
![Data Model View](Images/data_model_view.png)
Insight: Clean single-table star-ready structure containing all employee metrics and DAX measures.

![Data Table View](Images/data_table_view.png)
Insight: Cleaned raw dataset with 1,416 employee records ready for Power BI reporting.

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/Adityaxtripathi/hr-analytics-powerbi-dashboard.git
   ```

## Conclusion
Attrition is heavily concentrated among younger employees (26–35 years), entry-level salary slabs (up to 5K), and Research & Development roles (especially Laboratory Technicians). Focused retention programs for these segments can significantly reduce turnover.

## Future Scope
- Add predictive attrition modeling using Python/Scikit-learn.
- Include overtime and work-life balance correlation visuals.
