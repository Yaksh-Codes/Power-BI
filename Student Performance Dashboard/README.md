<div align="center">

# 🎓 Student Performance Analytics Dashboard

### An interactive Power BI report on academics, attendance and behavior

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-1F3A5F)
![Power Query](https://img.shields.io/badge/Power%20Query-M-2A9D8F)
![Data](https://img.shields.io/badge/Data-Excel%20(.xlsx)-217346?logo=microsoftexcel&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

*Quality is our Motto.*

</div>

---

## 📌 Table of Contents

1. [Project Overview](#-project-overview)
2. [Dashboard Preview](#-dashboard-preview)
3. [Key Features](#-key-features)
4. [Dataset Description](#-dataset-description)
5. [Data Model](#-data-model)
6. [Data Cleaning](#-data-cleaning-power-query)
7. [DAX Measures](#-dax-measures)
8. [Report Pages and Visuals](#-report-pages-and-visuals)
9. [Interactivity](#-interactivity)
10. [Key Insights](#-key-insights)
11. [Repository Structure](#-repository-structure)
12. [How to Use](#-how-to-use)
13. [Limitations](#-limitations)
14. [Future Enhancements](#-future-enhancements)
15. [Author](#-author)

---

## 🎯 Project Overview

This project turns four raw Excel datasets (students, exam scores, daily attendance and behavior records) into a single interactive **Power BI dashboard**. It helps school staff answer questions such as:

- How are students performing by **subject, class and term**?
- What is the overall **attendance rate**, and how does it vary by class or section?
- Which **behavior types** are most common, and are they positive or negative?
- How is one **individual student** doing across academics, attendance and behavior?

The project covers the full BI workflow: **data cleaning, data modeling, DAX calculations, visualization, interactivity and mobile layout**.

---

## 🖼️ Dashboard Preview

> Replace the placeholders below with your own screenshots (save them in the `/images` folder).

| Academic View | Behavioral View |
|:---:|:---:|
| ![Academic](images/academic_dashboard.png) | ![Behavioral](images/behavioral_dashboard.png) |
---

## ✨ Key Features

- 📊 **KPI cards:** Total Students, Average Attendance and Average Score
- 📈 **Trend analysis:** performance by Term (line chart)
- 🏫 **Class and subject comparison:** clustered bar chart
- 🍩 **Behavior distribution:** donut chart by behavior type
- 🟩🟥 **Conditional formatting:** green for scores above 80% and red for scores below 40%
- 🎛️ **Slicers:** Class, Section, Subject and Term
- 🔍 **Drillthrough:** a full profile page for each individual student
- 💬 **Tooltips:** hover over a chart to see extra metrics
- 🔖 **Bookmark navigation:** switch between Academic and Behavioral views
- 📱 **Mobile layout:** optimized for the Power BI mobile app

---

## 📂 Dataset Description

All source files are in the `/data` folder.

| File | Rows | Description |
|---|---:|---|
| `Students.xlsx` | 1,000 | Student master data |
| `Scores.xlsx` | 30,000 | Exam results (30 scores per student) |
| `Attendance.xlsx` | 100,000 | Daily attendance records |
| `Behavior.xlsx` | 6,500 | Behavior incident and recognition records |

### Data Dictionary

**Students**

| Column | Type | Description |
|---|---|---|
| `StudentID` | Text | Unique student identifier (primary key) |
| `Name` | Text | Student full name |
| `Gender` | Text | Male or Female |
| `Class` | Whole number | Class from 1 to 12 |
| `Section` | Text | A, B or C |

**Scores**

| Column | Type | Description |
|---|---|---|
| `StudentID` | Text | Foreign key to Students |
| `Subject` | Text | English, Geography, History, Math or Science |
| `ExamType` | Text | Unit Test, Mid Term or Final Exam |
| `Score` | Whole number | Marks obtained |
| `MaxScore` | Whole number | Maximum marks (100 for every record) |
| `Term` | Text | Term 1, Term 2 or Term 3 |

**Attendance**

| Column | Type | Description |
|---|---|---|
| `StudentID` | Text | Foreign key to Students |
| `Date` | Date | Attendance date (16 Jun 2024 to 16 Jun 2025) |
| `Status` | Text | Present or Absent |
| `Reason` | Text | Reason for absence (blank for Present records) |

**Behavior**

| Column | Type | Description |
|---|---|---|
| `StudentID` | Text | Foreign key to Students |
| `Date` | Date | Date of the record |
| `BehaviorType` | Text | Disruptive, Late, Helpful, Participative or Absent without notice |
| `Notes` | Text | Free-text comment (removed in cleaning) |

---

## 🧩 Data Model

The model is a **star schema**: `Students` is the dimension table, and `Scores`, `Attendance` and `Behavior` are fact tables. Each relationship is **one-to-many** with **single-direction** filtering from Students to the fact tables.

```mermaid
erDiagram
    STUDENTS ||--o{ SCORES : "StudentID"
    STUDENTS ||--o{ ATTENDANCE : "StudentID"
    STUDENTS ||--o{ BEHAVIOR : "StudentID"

    STUDENTS {
        text StudentID PK
        text Name
        text Gender
        int Class
        text Section
    }
    SCORES {
        text StudentID FK
        text Subject
        text ExamType
        int Score
        int MaxScore
        text Term
    }
    ATTENDANCE {
        text StudentID FK
        date Date
        text Status
        text Reason
    }
    BEHAVIOR {
        text StudentID FK
        date Date
        text BehaviorType
        text BehaviorCategory
    }
```

---

## 🧹 Data Cleaning (Power Query)

| Step | Action |
|---|---|
| 1 | Loaded all four Excel files and promoted the first row to headers |
| 2 | Corrected data types (`Date` as Date, `Score`, `MaxScore` and `Class` as Whole Number, the rest as Text) |
| 3 | Trimmed whitespace in all text columns |
| 4 | Replaced null values in `Attendance[Reason]` with `Not Applicable` |
| 5 | Removed the unused `Behavior[Notes]` column |
| 6 | Added `Behavior[Behavior Category]`: **Positive** (Helpful, Participative) and **Negative** (Disruptive, Late, Absent without notice) |
| 7 | Verified there were no duplicate StudentIDs and no missing scores |

---

## 📐 DAX Measures

```DAX
-- Calculated column in Scores
% Score = DIVIDE(Scores[Score], Scores[MaxScore], 0)

-- Measures
Avg % Score = DIVIDE(SUM(Scores[Score]), SUM(Scores[MaxScore]))

Average Score per Subject = AVERAGE(Scores[Score])

Attendance % =
DIVIDE(
    CALCULATE(COUNTROWS(Attendance), Attendance[Status] = "Present"),
    COUNTROWS(Attendance)
)

Behavior Count per Type = COUNTROWS(Behavior)

Total Students = DISTINCTCOUNT(Students[StudentID])

Performance Category =
VAR p = [Avg % Score]
RETURN
    IF(ISBLANK(p), BLANK(),
        SWITCH(TRUE(),
            p >= 0.55, "High",
            p >= 0.45, "Medium",
            "Low"))
```

> **Note on thresholds:** student-level average scores in this dataset range from about 34% to 69%, and none exceed 80%. A High/Medium/Low rule at 80% / 40% would classify almost every student as "Medium", so the category uses 55% / 45% instead. The **80% / 40% colors** are applied at the individual score level in the table, where both extremes occur.

---

## 📊 Report Pages and Visuals

### Page 1: Academic Dashboard

| Visual | Fields |
|---|---|
| KPI cards | Total Students, Attendance %, Avg % Score, Average Score per Subject |
| Clustered bar chart | Axis: Class, Legend: Subject, Values: Average Score per Subject |
| Line chart | Axis: Term, Values: Avg % Score |
| Table with conditional formatting | Student, Class, Subject, ExamType, Term, Score, % Score |
| Slicers | Class, Section, Subject, Term |

### Page 2: Behavioral Dashboard

| Visual | Fields |
|---|---|
| Donut chart | Behavior type distribution |
| Clustered bar chart | Behavior Category (Positive / Negative) by Class |
| KPI cards | Total Students, Behavior record count |
| Slicers | Class, Section, Behavior Type |

### Page 3: Student Profile (hidden drillthrough page)

Name, Class and Section, plus the student's Avg % Score, Attendance %, Performance Category, subject-wise scores, term trend and behavior breakdown.

### Page 4: Tooltip (hidden page)

A compact page showing average score, attendance and exam-type performance when hovering over the bar chart.

---

## 🖱️ Interactivity

| Feature | How it works |
|---|---|
| **Slicers** | Class and Section are synced across pages. Subject and Term apply to the Academic page. |
| **Drillthrough** | Right-click a student in the table and choose *Drill through → Student Profile*. |
| **Tooltips** | Hover over bars to see a report-page tooltip with extra metrics. |
| **Bookmarks** | The bookmark navigator switches between *Academic View* and *Behavioral View*. |
| **Mobile layout** | A phone-friendly layout with KPI cards, charts and a slicer. |

---

## 🔎 Key Insights

All figures below are calculated from the provided dataset.

| Area | Finding |
|---|---|
| **Overall performance** | The average score is about **49.9%** across 30,000 exam records. |
| **By subject** | Subjects are very close: Math **50.8**, Science **50.0**, English **49.8**, History **49.5**, Geography **49.2**. |
| **By term** | Term 1 **49.7**, Term 2 **49.6** and Term 3 **50.3**, so no clear trend over time. |
| **Student spread** | Individual student averages range from about **34% to 69%**. No student averages 80% or higher, and 28 students average below 40%. |
| **Score extremes** | About **19%** of individual scores are above 80% and about **40%** are below 40%. |
| **Attendance** | Overall attendance is **90.0%** (90,048 Present out of 100,000 records). |
| **Behavior** | Of 6,500 records, Disruptive is the highest with **1,333**, followed by Late (1,302), Helpful (1,299), Participative (1,294) and Absent without notice (1,272). |

**Recommendations**

- Prioritize the 28 students averaging below 40% for academic support.
- Review Geography and History, which have the lowest averages, even though differences are small.
- Monitor Disruptive and Late behavior, which together make up about 40% of all records.

---

## 🗂️ Repository Structure

```
📦 student-performance-powerbi
 ┣ 📂 data
 ┃ ┣ 📄 Students.xlsx
 ┃ ┣ 📄 Scores.xlsx
 ┃ ┣ 📄 Attendance.xlsx
 ┃ ┗ 📄 Behavior.xlsx
 ┣ 📂 images
 ┃ ┣ 🖼️ academic_dashboard.png
 ┃ ┣ 🖼️ behavioral_dashboard.png
 ┣ 📊 School_Performance_Dashboard.pbix
 ┗ 📄 README.md
```

---

## 🚀 How to Use

**Requirements:** [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).

1. **Clone** the repository:
   ```bash
   git clone https://github.com/<your-username>/student-performance-powerbi.git
   ```
2. Open **`School_Performance_Dashboard.pbix`** in Power BI Desktop.
3. If Power BI shows a data source error, go to **Home → Transform data → Data source settings**, click **Change Source**, and point each file to the `/data` folder on your computer.
4. Click **Refresh** to reload the data.
5. Use the slicers and the bookmark buttons to explore. In Desktop, hold **Ctrl** and click buttons to activate them.

---

## ⚠️ Limitations

- The dataset appears to be **synthetic**, with evenly spread values, so patterns across subjects, terms and behavior types are mostly flat.
- `Term` exists only in the Scores table, so the Term slicer does not filter attendance or behavior visuals.
- The Performance Category thresholds (55% / 45%) were chosen to fit the data distribution and may need adjusting for real school data.

---

## 🔮 Future Enhancements

- Add a **Date table** and monthly attendance trends
- Link terms to calendar dates so Term can filter attendance and behavior
- Add **Row-Level Security** so teachers see only their own classes
- Publish to **Power BI Service** with scheduled refresh
- Add an **at-risk student** indicator combining low scores, low attendance and negative behavior

---

## 👤 Author

**Yaksh Patel**
- GitHub: [@Yaksh-Codes](https://github.com/Yaksh-Codes)
- LinkedIn: [Yaksh19](https://www.linkedin.com/in/Yaksh19)

---

<div align="center">

⭐ If you found this project useful, please consider giving it a star!

</div>
