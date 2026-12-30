# Student Performance Analysis

## Project Overview

This project explores the factors associated with student academic performance using SQL and Tableau.

The aim was to investigate how factors such as attendance, hours studied and tutoring relate to exam results, identify patterns within the data, and translate the findings into practical recommendations for an educational provider.

The analysis was carried out using SQL for data exploration and aggregation, with Tableau used to create an interactive dashboard.

## Tools Used

- **SQL (MySQL):** Data exploration, aggregation, calculated fields and analysis.
- **Tableau:** Data visualisation, dashboard development and KPI reporting.

## Key Analysis Areas

The project investigates four main areas:

1. **Attendance and exam performance** – Comparing average exam scores across attendance bands.
2. **Study hours and exam performance** – Exploring the relationship between time spent studying and exam results.
3. **Tutoring and exam performance** – Comparing average scores across different levels of tutoring participation.
4. **Score change distribution** – Examining how score changes are distributed across the student population.

## Key Findings

- **Attendance:** Students in higher attendance bands generally achieved higher average exam scores, suggesting a positive relationship between attendance and academic performance.
- **Study hours:** More study hours were generally associated with higher exam scores, although the relationship was relatively modest and appeared to level off at higher study-hour levels.
- **Tutoring:** Students who received tutoring generally achieved higher average scores, although the differences between tutoring groups were relatively small.
- **Score changes:** The average score change was -7.84 points, while 32.39% of students recorded an improvement. This suggests that score improvements were not typical across the dataset.

## Dashboard Overview

The Tableau dashboard brings the analysis together through four KPI indicators and four visualisations.

**Key Performance Indicators:**
- Total Students: 6,607
- Average Exam Score: 67.24
- Average Score Change: -7.84 points
- Students Improved: 32.39%

**Visualisations:**
- Hours Studied vs Average Exam Score
- Attendance Band vs Average Exam Score
- Tutoring Sessions vs Average Exam Score
- Score Change Distribution

![Student Performance Dashboard](screenshots/student-performance-dashboard.png)

## Recommendations

Based on the findings, the following actions could be considered by an educational provider:

1. **Monitor attendance more closely:** Higher attendance is associated with stronger exam performance. Schools could identify students with lower attendance and investigate potential barriers to participation, offering targeted support where appropriate.

2. **Encourage effective study habits:** Study hours show a positive relationship with exam performance, but the relationship is not unlimited. Rather than simply encouraging students to study for longer, schools could focus on structured revision, study techniques and the quality of learning.

3. **Evaluate tutoring provision:** Students receiving tutoring generally performed better, but the differences between groups were relatively small. Educational providers could assess which tutoring approaches are most effective and whether support is reaching students who need it most.

4. **Investigate the decline in scores:** With an average score change of -7.84 points and only 32.39% of students improving, further investigation may be needed to understand why scores declined for much of the student population. This could help identify areas where additional academic support is required.

## Limitations

- The analysis identifies associations rather than proving cause and effect.
- Other factors may influence exam performance, including prior attainment, learning environment and individual circumstances.
- Differences between tutoring groups do not necessarily mean tutoring itself caused the differences in exam scores.
- The dataset represents a particular sample of students, so findings should not automatically be generalised to all educational settings.

## Conclusion

This project demonstrates how SQL and Tableau can be used together to explore student performance, identify relationships between educational factors and communicate findings through an interactive dashboard.

The analysis highlights attendance, study habits and tutoring as areas worth investigating, while also identifying a wider pattern of declining scores that may require further attention.

The project helped develop practical skills in SQL querying, data analysis, KPI reporting and Tableau dashboard development.
