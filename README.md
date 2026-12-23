# Student Performance Analysis

##  Project Overview
This project analyses factors affecting student exam performance using SQL and Tableau.

The objective was to identify relationships between:
- Study hours
- Attendance levels
- Tutoring sessions
- Score improvement

---

##  Tools Used
- MySQL (Data Analysis)
- Tableau Public (Dashboard & Visualisation)

---

##  Key Metrics Built
- Average Score Change
- % of Students Improved
- Average Exam Score
- Total Students

---

##  Analysis Performed (SQL)
Example queries included:

- Average score by attendance band
- Average score by tutoring sessions
- Score change distribution
- Study hours vs exam score

Full SQL script available:
`sql_queries/student_performance_analysis.sql`

---

##  Tableau Dashboard
The dashboard highlights:

- KPI overview
- Study hours vs average exam score
- Attendance band impact
- Tutoring session comparison
- Score change distribution 

Dashboard file:
`tableau_dashboard/Student_Performance_Dashboard.twbx`

Preview:

![Dashboard Screenshot](screenshots/dashboard.png)

---

## Key Insights

- **Attendance matters:** Students with higher attendance generally achieved stronger exam results, with the 90–100% attendance group achieving the highest average score.
- **Study hours correlate with performance:** Students who studied for more hours generally achieved better exam results, suggesting a positive relationship between study time and academic performance.
- **Tutoring shows a positive association:** Students with tutoring sessions generally achieved slightly higher average exam scores, although the differences were relatively modest.
- **Score improvement was limited:** Most students experienced relatively little change in their scores, with approximately 32.39% improving by more than one point.

---

##  What This Project Demonstrates
- SQL aggregations and grouping
- Calculated fields and derived metrics
- Histogram creation
- Dashboard layout and KPI design
- Translating data into business-style insights
