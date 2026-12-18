# 📊 Accenture HR & Workforce Analytics Dashboard (Power BI)

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Data%20Analysis%20Expressions-0078D4?style=for-the-badge)
![Data Modeling](https://img.shields.io/badge/Data%20Modeling-Star%20Schema-6A1B9A?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-2E7D32?style=for-the-badge)

An end-to-end **HR & Workforce Analytics Dashboard** built in **Microsoft Power BI** to transform raw employee data into actionable executive insights. This interactive multi-page report helps leadership monitor headcount, attrition drivers, compensation efficiency, performance ratings, promotions, and training effectiveness—all in one unified view.

---

## 🎬 Live Dashboard Preview (GIF)

> **📌 Kaha kaunsa GIF dalna hai (For You):**
> Screen recorder (jaise **ScreenToGif**, **OBS**, ya **ShareX**) se ek **15–20 second** ka smooth GIF record karein jisme aap **Home Page** se start karke har page tab par click karein, slicers (`Department`, `Location`, `Grade`) use karein, aur kisi bar/map par hover karein. Use `assets/dashboard-demo.gif` naam se save karein aur neeche diye link mein path rakh dein.

![Full Dashboard Demo](assets/dashboard-demo.gif)

---

## 🧭 Table of Contents
1. [Project Overview & Business Problem](#-project-overview--business-problem)
2. [Dashboard Pages Breakdown](#-dashboard-pages-breakdown)
   - [Home Page (Landing Navigation)](#1-home-page-landing-navigation)
   - [Executive Summary](#2-executive-summary)
   - [Workforce Overview](#3-workforce-overview)
   - [Attrition & Retention Analysis](#4-attrition--retention-analysis)
   - [Compensation Analytics](#5-compensation-analytics)
   - [Performance & Promotion Analytics](#6-performance--promotion-analytics)
3. [Data Model Architecture](#-data-model-architecture)
4. [Key DAX Measures & Logic](#-key-dax-measures--logic)
5. [Key Insights & Recommendations](#-key-insights--recommendations)
6. [How to Use / Explore](#-how-to-use--explore)

---

## 🎯 Project Overview & Business Problem

Organizations often struggle with fragmented HR data across recruitment, attrition, payroll, performance, and training. Without a centralized analytics system, leadership cannot easily identify:
- Why and where employees are leaving (*Attrition hotspots*).
- Whether salary bands are competitive enough to retain top talent.
- Which departments have the strongest promotion rates and training completion.
- How overall workforce health compares across business units and locations.

**Objective:** Design a clean, executive-ready Power BI dashboard using a **Star Schema** data model that answers all HR questions interactively in seconds.

---

## 📑 Dashboard Pages Breakdown

### 1. Home Page (Landing Navigation)
A sleek welcome screen designed for effortless presentation and one-click navigation across all report modules.

- **Features:** Clean executive branding, project summary, and interactive navigation buttons to jump directly to **Workforce Overview**, **Attrition & Retention**, **Compensation**, **Performance & Promotion**, and **Executive Summary**.
- **User Experience:** Eliminates tab clutter and gives stakeholders an app-like experience right from launch.

> **📌 GIF #1 (Home Page):** 
![Home Page Navigation]<img width="1600" height="900" alt="WhatsApp Image 2026-12-17 at 11 15 39 AM" src="https://github.com/user-attachments/assets/db028163-e7f4-40ed-b64c-bcedcfa93388" />


---

### 2. Executive Summary
A bird's-eye view of the entire organization's health for quick C-suite decision-making.

- **Top KPIs:**
  - **Total Employees** (`12,540` | *vs PY: +11.67%*)
  - **Attrition Rate** (`11.4%` | *vs PY: -1.7 pp improved*)
  - **Average Salary (LPA)** (`₹ 10.8` | *vs PY: +12.50%*)
  - **Promotion Rate** (`8.6%` | *vs PY: +1.0 pp*)
  - **High Performers** (`2,145` | *vs PY: +13.49%*)
- **Visuals Included:**
  1. **Employee Lifecycle Funnel:** Tracks conversion from `Applicants` → `Interviews` → `Offers` → `Joined` → `Retained (Active)`.
  2. **Workforce Cost by Department (₹ Cr):** Treemap comparing total compensation investment across `Technology`, `Consulting`, `Operations`, `Finance`, `Strategy`, and `HR`.
  3. **Employee Distribution by Location:** Bubble map across major Indian hubs (`Bengaluru`, `Hyderabad`, `Mumbai`, `Pune`, `Gurugram`, `Chennai`, `Noida`, `Kolkata`).
  4. **Attrition % vs Average Salary (LPA):** Scatter plot identifying high-risk, low-pay departments vs. stable, high-pay units.
  5. **Department Health Scorecard:** Consolidated table featuring a custom **`Health Score` (0–100)** with conditional formatting status badges (`Excellent`, `Good`, `Average`, `Needs Attention`).

> **📌 GIF #2 (Executive Summary):** 
![Executive Summary Demo]<img width="674" height="376" alt="Screenshot 2026-12-18 135454" src="https://github.com/user-attachments/assets/0f1fc199-f3b2-402b-a70d-55872d483471" />



---

### 3. Workforce Overview
Tracks headcount composition, tenure, demographics, and organizational structure.

- **Core Visuals:** Active employee trends, headcount distribution by `Department`, `Job Level`, `Gender` (Donut chart), `Location`, and `Tenure Group`.
- **Interactive Slicers:** Filter dynamically by `Department`, `Location`, and `Job Level`.

> **📌 Screenshot / GIF #3:**
![Workforce Overview]<img width="673" height="380" alt="Screenshot 2026-12-18 135611" src="https://github.com/user-attachments/assets/78f04325-c23e-44a7-9a20-ab87cb3a6c61" />


---

### 4. Attrition & Retention Analysis
Deep-dives into *who* is leaving, *when* they leave, and *which segments* need urgent retention strategies.

- **Core Visuals:**
  - **Attrition by Tenure, Age Group, & Job Level**
  - **High-Risk Segment Analysis (Treemap)**
  - **Attrition Trend Over Time (Line Chart)**
  - **Attrition by Location (Map)**
  - **Detailed Employee Attrition Table**

> **📌 Screenshot / GIF #4:** 
![Attrition Analysis]<img width="671" height="377" alt="Screenshot 2026-12-18 135633" src="https://github.com/user-attachments/assets/909e7cf9-91ed-4028-8bfd-74c3ce317739" />


---

### 5. Compensation Analytics
Evaluates payroll spend, salary fairness, and compensation competitiveness across departments and grades.

- **Core Visuals:** Average Salary (LPA) by Department/Job Level, salary distribution, and compensation vs. performance/attrition comparisons.

> **📌 Screenshot #5:**.
![Compensation Analytics]<img width="673" height="377" alt="Screenshot 2026-12-18 135712" src="https://github.com/user-attachments/assets/20e535b8-0ad4-49db-83c1-8e03bb653827" />


---

### 6. Performance & Promotion Analytics
Measures workforce effectiveness, career growth, and learning impact.

- **Top KPIs:**
  - **Avg Performance Rating** (`4.1 / 5`)
  - **Promotion Rate** (`8.6%`)
  - **High Performers** (`2,145`)
  - **Training Completion %** (`92.0%`)
- **Visuals Included:**
  1. **Performance Rating Distribution:** Column chart spanning ratings `1` through `5`.
  2. **Promotions by Department:** Horizontal bar chart highlighting top promoting departments (`Technology`, `Consulting`, `Operations`, etc.).
  3. **Training Completion Analysis:** Donut chart breaking down `Completed` vs. `Pending` trainings (`92.0%` vs `8.0%`).
  4. **Performance by Location (High Performers):** Geo-map showing where top talent is concentrated.
  5. **Promotion Trend (Drill down: Year > Quarter > Month):** Interactive line chart tracking promotions over time.
  6. **Talent Scorecard (Drill down: Department > Team):** Matrix combining Employees, Avg Rating, Promotions, Promotion Rate %, Training Completion %, High Performers, and High Performer %.
- **Top Slicers:** `Grade` and `Business Unit` dropdown filters with **"Select All"** support.

> **📌 GIF #6 (Performance & Promotion):** 
![Performance & Promotion Demo]<img width="669" height="377" alt="Screenshot 2026-12-18 135730" src="https://github.com/user-attachments/assets/2ee6106e-cf22-42ff-99ea-263c0667aee5" />


---

## 🗂 Data Model Architecture

The dashboard follows a clean **Star Schema** connecting Dimension tables (`Dim*`) to Fact tables (`Fact*`) for fast filtering and accurate DAX calculations:

| Category | Tables Included |
| :--- | :--- |
| **Dimension Tables** | `DimDate`, `DimDepartment`, `DimEmployee`, `DimJobLevel`, `DimLocation` |
| **Fact Tables** | `FactAttrition`, `FactCompensation`, `FactPerformance`, `FactRecruitment`, `FactTraining`, `FactWorkforce` |

> **📌 Screenshot #7 (Optional):** 
![Data Model Star Schema]<img width="867" height="373" alt="Screenshot 2026-12-18 111628" src="https://github.com/user-attachments/assets/37c03a44-ad91-40f6-95b7-3cba47447ad7" />


---

## 🧮 Key DAX Measures & Logic

A few core DAX measures powering the KPIs and dynamic visuals:

```DAX
-- Total Promoted Employees (Whole Number)
Promoted Employees = SUM(FactPerformance[PromotedFlag])

-- Completed Trainings Count
Completed Trainings =
CALCULATE(
    COUNT(FactTraining[EmployeeID]),
    FactTraining[CompletedFlag] = 1
)

-- Pending Trainings Count
Pending Trainings =
CALCULATE(
    COUNT(FactTraining[EmployeeID]),
    FactTraining[CompletedFlag] = 0
)

-- Department Health Score (0 - 100 Scale)
Health Score =
VAR AttrScore  = (1 - [Attrition Rate]) * 25
VAR PerfScore  = (AVERAGE(FactPerformance[PerformanceRating]) / 5) * 25
VAR PromoScore = AVERAGE(FactPerformance[PromotedFlag]) * 25
VAR TrainScore = AVERAGE(FactTraining[CompletedFlag]) * 25
RETURN
ROUND(AttrScore + PerfScore + PromoScore + TrainScore, 0)
```

---

## 💡 Key Insights & Recommendations

- **Talent Concentration:** `Technology` and `Consulting` account for the largest share of headcount, workforce cost, and promotions.
- **Retention Focus:** Departments with lower average salaries (e.g., `Operations`) show higher attrition rates—targeted compensation reviews and career pathing can reduce turnover.
- **Learning Culture:** Strong training completion (`92.0%`) correlates positively with high performance ratings and internal promotion readiness.
- **Geo Strategy:** `Bengaluru`, `Hyderabad`, `Mumbai`, and `Gurugram` serve as the primary hubs for high performers and should remain focus zones for leadership programs.

---

## 🚀 How to Use / Explore

1. Download the `.pbix` file from this repository.
2. Open it in **Microsoft Power BI Desktop**.
3. Start from the **Home Page** and click any navigation button to explore a specific HR domain.
4. Use the top dropdown slicers (`Grade`, `Business Unit`, `Department`, `Location`) or click directly on any chart bar/map bubble to cross-filter the entire page.

---

*Built with dedication to turn raw HR data into clear, executive-ready storytelling.*
