# ConveGenius Power BI Dashboard

## Vidya Samiksha Kendra — Education Analytics

---

## 1. Project Overview

This **Power BI dashboard** was built for **ConveGenius** as part of the **Senior Data Analyst assignment**.  
It analyzes education data across:

- **8 Districts**
- **9,032 Schools**
- **20,000+ Teachers**
- **152,000+ Students**

The dashboard consists of **3 interactive pages**:

1. **School Overview Dashboard**
2. **Assessment Analysis Dashboard**
3. **Attendance Analysis Dashboard**

---

# 2. Data Sources

The following **Excel datasets** were used:

| File Name | Description | Records |
|-----------|-------------|--------|
| School_Registry.xlsx | School info, infrastructure, location | 9,032 schools |
| Teacher_Registry.xlsx | Teacher details, designation, DOB | 19,929 teachers |
| Student_Registry.xlsx | Student details, class, gender | 152,371 students |
| Assessment_Dataset.xlsx | Student test scores (A/B/C/D answers) | 456,687 records |
| Attendance_Dataset.xlsx | Teacher & student daily attendance | 21,171 + 152,328 records |

---

# 3. Data Model & Relationships

| From Table | Column | To Table | Column | Type |
|------------|--------|---------|--------|------|
| School Registry | School_Code | Teacher Registry | School_Code | One to Many |
| School Registry | School_Code | Student Registry | School_code | One to Many |
| Student Registry | Student_id | Student Attendance Table | student_id | One to Many |
| Teacher Registry | Employee_Code | Teacher Attendance Table | teacher_id | One to Many |
| Student Registry | Student_id | Data Sheet | Student_id | One to Many |

---

# 4. DAX Measures Created

## Page 1 — School Overview

| Measure Name | Formula / Description |
|---------------|-----------------------|
| Total Schools | DISTINCTCOUNT('School Registry'[School_Code]) |
| Total Teachers | DISTINCTCOUNT('Teacher Registry'[Employee_Code]) |
| Total Students | DISTINCTCOUNT('Student Registry'[Student_id]) |
| Avg Teacher Experience | AVERAGEX — DATEDIFF(Appointment_Date, TODAY(), YEAR) |
| PTR Ratio | DIVIDE([Total Students], [Total Teachers], 0) |
| School to Student Ratio | DIVIDE([Total Students], [Total Schools], 0) |
| Teachers Retiring in 5 Years | Teachers aged 55–60 years using DOB |
| Infrastructure Score | Sum of 5 infrastructure indicators per school |
| PTR Category | IF PTR > 30 = High PTR, else Normal PTR |

---

## Page 2 — Assessment Analysis

| Measure Name | Formula / Description |
|---------------|-----------------------|
| Students in Assessment | DISTINCTCOUNT('Data Sheet'[Student_id]) |
| Schools in Assessment | DISTINCTCOUNT('Student Registry'[School_code]) |
| Average Score | AVERAGEX on Data Sheet rows |
| LO Count | COUNTROWS('Test Ans') |
| Student Level | SWITCH — Beginner / Basic / Intermediate / Advanced |

---

## Page 3 — Attendance Analysis

| Measure Name | Formula / Description |
|---------------|-----------------------|
| Teacher Attendance % | DIVIDE(Distinct teachers in attendance, Total teachers) * 100 |
| Student Attendance % | DIVIDE(Distinct students in attendance, Total students) * 100 |
| Avg Teacher Present | Count of teacher attendance records |
| Avg Student Present | Count of student attendance records |
| Schools Marked Teacher Attendance % | % of teachers who have attendance records |
| Schools Marked Student Attendance % | % of students who have attendance records |

---

# 5. Dashboard Pages & Visuals

## Page 1 — School Overview Dashboard

### Slicers
- District Name
- Block Name
- School Name
- School Management
- Session Type
- School Category

### KPI Cards

- Total Schools — **9,032**
- Total Teachers — **20K**
- Total Students — **152K**
- Avg Teacher Experience — **16.51 years**
- PTR Ratio — **7.66**
- School to Student Ratio — **16.87**

### Charts

- **Line Chart** — District Wise School Count with PTR Category
- **Bar Chart** — Teachers Retiring in Next 5 Years by Designation
- **Table** — Top 10 Schools by Infrastructure Score

---

## Page 2 — Assessment Analysis Dashboard

### Slicers
- District Name
- Block Name
- School Name
- School Management
- Subject
- Class ID

### KPI Cards

- Average Score — **3.00**
- Schools in Assessment — **9,016**
- Students in Assessment — **152K**

### Charts

- Bar Chart — Students in Assessment by Class
- Bar Chart — Top 10 Learning Outcomes
- Bar Chart — Bottom 10 Learning Outcomes
- Matrix Table — District / Block / School Performance

### Interactive Features

- Bookmark Buttons for **Top 10 / Bottom 10 switch**

---

## Page 3 — Attendance Analysis Dashboard

### Slicers

- District Name
- Block Name
- School Name
- School Management
- Session Type
- School Category

### KPI Cards

- Teacher Attendance % — **100%**
- Student Attendance % — **99.97%**
- Avg Teacher Present — **21.17K**
- Avg Student Present — **152.33K**
- Schools Marked Teacher Attendance % — **106.37%**
- Schools Marked Student Attendance % — **99.97%**

### Charts

- Scatter Chart — **Attendance vs Student Performance**
- Matrix Table — **District/Block/School Performance**

---

# 6. Design & Formatting

| Element | Style |
|--------|------|
| Header Bar | Dark Blue `#1F4E79` |
| Page Background | Light Blue `#EBF3FB` |
| Cards | White background, blue border |
| Charts | White background, rounded corners |
| Slicers | White background |
| Font | Arial |
| Theme | Professional Blue Corporate Theme |

---

# 7. Advanced Features

- Bookmark Navigation (Top / Bottom Learning Outcomes)
- Interactive Buttons
- Drill Down Matrix (District → Block → School)
- PTR Color Coding
  - 🔴 High PTR (>30)
  - 🔵 Normal PTR (≤30)
- Cross Filtering
- Infrastructure Composite Scoring

---

# 8. How to Use the Dashboard

## Opening the Dashboard

1. Open **Power BI Desktop**
2. Click **File → Open**
3. Select **ConveGenius_Dashboard.pbix**

---

## Using Slicers

- Click a slicer value to filter visuals
- Hold **Ctrl** to select multiple values
- Use the **eraser icon** to clear filters

---

## Using Drill Down

1. Click **+ icon** next to District
2. Expand to **Block level**
3. Expand again to **School level**

---

## Top 10 / Bottom 10 Switch

- Click **Top 10** → Best Learning Outcomes
- Click **Bottom 10** → Lowest Learning Outcomes

---

# 9. File Information

| Property | Value |
|---------|------|
| File Name | ConveGenius_Dashboard.pbix |
| Tool Used | Microsoft Power BI Desktop |
| Pages | 3 |
| Total Visuals | 25+ |
| Total Measures | 20+ |
| Data Source | Excel (.xlsx) |
| Theme Color | #1F4E79 |
| Created For | ConveGenius – Senior Data Analyst Assignment |

---

## ConveGenius — Vidya Samiksha Kendra  
**Education Analytics Dashboard**
