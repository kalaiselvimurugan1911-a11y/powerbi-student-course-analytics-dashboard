# 🎓 Student Course Analytics Dashboard | Power BI

An interactive **Student Course Analytics Dashboard** built with Microsoft Power BI to explore student course enrolment, course fees, student demographics, and certificate issuance across 2021–2023.

The project combines student course records with student details to demonstrate how Power BI can turn tabular data into an interactive business intelligence report.

## 📌 Project Overview

This dashboard provides a visual overview of student and course information. Users can filter the report by **year, city, and course** to explore the selected records and compare course-related metrics.

## ✨ Dashboard Features

- **Course Fee Analysis:** View fee totals by course.
- **Student Count:** Display the number of students represented by the current filter selection.
- **Certificate Status:** Explore certificate-issuance status.
- **Course Analysis by Day:** Compare course records by day.
- **Age-Group Analysis:** Explore the age-group distribution of course records.
- **Interactive Filters:** Filter the dashboard by year, city, and course.

> Dashboard values change according to the filters selected. Interpret each visual using its displayed title and aggregation.

## 🖥️ Dashboard Preview

![Student Course Analytics Dashboard](student%20dashboard.png)

## 🗂️ Repository Structure

```text
powerbi-student-course-analytics-dashboard/
├── README.md
├── EX-1.pbix
├── Student Personal Details.xlsx
├── student dashboard.png
└── Student Course Details/
    ├── SD-2021.txt
    ├── SD-2022.txt
    └── SD-2023.txt
```

## 📁 Data Files

| File | Purpose |
|---|---|
| `EX-1.pbix` | Power BI report file |
| `Student Personal Details.xlsx` | Student details workbook for 2021–2023 |
| `SD-2021.txt` | Student course records for 2021 |
| `SD-2022.txt` | Student course records for 2022 |
| `SD-2023.txt` | Student course records for 2023 |
| `student dashboard.png` | Dashboard preview image |

The provided data includes fields such as student name, age, contact details, city, state, course, date, fee, and certificate status.

## 🛠️ Tools & Technologies

- **Microsoft Power BI Desktop** — report creation and interactive visualizations
- **Microsoft Excel** — student details and tabular data
- **Text files (TXT)** — yearly course records
- **Data visualization** — charts, KPI cards, a gauge, a doughnut chart, and slicers

## 🚀 How to Open the Project

1. Download or clone this repository.
2. Install and open **Microsoft Power BI Desktop**.
3. Open `EX-1.pbix`.
4. If Power BI reports a missing data source, update the source paths to match the files in this repository.
5. Use the Year, City, and Course filters to explore the dashboard.

## 💼 Skills Demonstrated

- Power BI report development
- Data visualization and dashboard layout
- Working with Excel and text-based data sources
- Exploring course fees and student records
- Interactive filtering and report navigation
- Presenting data for easier analysis

## 🔮 Possible Improvements

- Add clearly labelled KPI cards for total fees and total students.
- Standardize field names and data types across the source files.
- Add year-over-year comparisons for course enrolment and fees.
- Improve chart titles, labels, and accessibility.
- Document key findings after validating the underlying data.

## 👩‍💻 Author

**Kalaiselvi M**  
Information Technology Student | Aspiring Data Analyst

- **GitHub:** https://github.com/kalaiselvimurugan1911-a11y

## 🔐 Data Privacy Notice

The source files appear to contain personal information, including names, phone numbers, and email addresses. **Before making this repository public, remove or anonymize personal information unless you have permission to publish it.** Use a sanitized dataset for a public portfolio.

---

*Created for learning and practicing Power BI, data analysis, and interactive dashboard development.*
