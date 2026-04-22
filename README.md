# 📊 Project Management Dashboard Automation  
### Google Sheets + Looker Studio + Apps Script + Real-Time Task Tracking

## 🚀 Project Overview

Designed and implemented a *real-time Project Management Dashboard* for a construction / interior design business to track employee productivity, task completion, deadlines, delayed projects, and weekly work assignments.

This solution replaced manual follow-ups and static Excel tracking with an automated system using:

- Google Sheets (Master Database)
- Looker Studio Dashboard
- Google Apps Script Automation
- Dynamic Filters & Weekly Reporting
- Role-based Access Control

---

# 🎯 Business Problems Solved

## Before Implementation

The business was facing multiple operational issues:

- No centralized task tracking system  
- Difficult to monitor employee workloads  
- No visibility on delayed tasks  
- Manual follow-up required with employees  
- No weekly planning dashboard  
- Anyone could edit sheet data accidentally  
- Completed tasks were getting changed later  
- Management had no real-time project visibility

---

# ✅ Solutions Implemented

## 1️⃣ Master Project Tracker (Google Sheets)

Created a centralized Google Sheet to manage:

- Project Name  
- Project Type  
- Category  
- Sub Category  
- Assigned Employee  
- Priority  
- Planned Start Date  
- Planned Finish Date  
- Actual Start Date  
- Actual Finish Date  
- Status (To Do / In Progress / Completed / Delayed)  
- Delay Days  
- Completion %

---

## 2️⃣ Data Security & Access Control

Implemented sheet-level protections:

### Managers Can:

✅ Update only Status column

### Managers Cannot:

❌ Edit formulas  
❌ Edit completed rows  
❌ Edit sensitive columns  
❌ Modify dashboard source structure

### Owner Can:

✅ Full control

---

## 3️⃣ Completed Task Lock Automation

Used *Google Apps Script* to automatically lock tasks once moved to *Completed*.

### Workflow:

- Manager updates status → Completed  
- Row becomes read-only  
- Only Owner can modify later  
- Prevents fake updates / accidental changes

---

## 4️⃣ Delay Tracking Automation

Created formulas to auto-calculate delays:

### Output Examples:

- On Track  
- 1 Day Delay  
- 3 Days Delay  
- 7 Days Delay

Used planned finish date vs current date / actual finish date.

---

## 5️⃣ Real-Time Looker Studio Dashboard

Connected Google Sheet directly to Looker Studio.

### Dashboard Includes:

## KPI Cards

- Total Tasks  
- Completed Tasks  
- Pending Tasks  
- Delayed Tasks  
- Completion %  

## Charts

- Employee Workload Distribution  
- Priority Breakdown  
- Category Progress  
- Status Donut Chart  
- Weekly Completion Tracking

---

## 6️⃣ Dynamic Filters Added

Users can filter dashboard by:

- Employee Name  
- Project Name  
- Category  
- Status  
- Priority  
- Date Range

---

## 7️⃣ Weekly Task Planning Dashboard

Configured dashboard to auto-show:

### Current Week Tasks

From:

*Monday → Sunday*

Employees can instantly see:

- This week assigned tasks  
- Deadlines  
- Pending work  
- Completed work

---

## 8️⃣ Employee Task Visibility

By selecting employee name, dashboard shows:

- Assigned tasks  
- Completion count  
- Pending tasks  
- Deadlines  
- Delayed tasks

---

## 9️⃣ Automated Email Notifications

Designed workflow where employees receive:

### Weekly Task Summary via Email

Includes:

- Tasks to complete this week  
- Due dates  
- Pending tasks  
- Priority tasks

---

# 🛠️ Tech Stack Used

| Tool | Usage |
|------|------|
| Google Sheets | Master Database |
| Google Apps Script | Automation / Access Control |
| Looker Studio | Dashboard / Visualization |
| Google Drive | Sharing / Permissions |
| Formulas | Delay Logic / Metrics |

---

# 📈 Business Impact

## Operational Improvements:

✅ Real-time management visibility  
✅ Reduced manual follow-up time  
✅ Improved employee accountability  
✅ Better deadline management  
✅ Zero accidental edits  
✅ Faster weekly planning  
✅ Better project completion tracking

---

# 🔐 Advanced Controls Added

- Completed tasks locked permanently  
- Managers restricted to status updates only  
- Sensitive fields protected  
- Sheet structure secured

---

# 📊 Example KPI Metrics

- Total Tasks: 711  
- Completed: 452  
- Pending: 255  
- Delayed: Dynamic  
- Completion Rate: Auto Calculated

---

# 🧠 Key Skills Demonstrated

- Business Process Automation  
- Dashboard Design  
- Data Visualization  
- Workflow Optimization  
- Access Management  
- KPI Reporting  
- Stakeholder Requirement Gathering  
- Google Workspace Automation

---

# 📌 Challenges Solved During Project

## Problem 1:

Dashboard counts were incorrect due to date filters.

### Solution:

Fixed metric aggregation and chart-level filters.

---

## Problem 2:

Managers were editing full sheet.

### Solution:

Protected entire sheet except status column.

---

## Problem 3:

Completed tasks were editable later.

### Solution:

Apps Script auto-lock logic implemented.

---

## Problem 4:

No weekly visibility.

### Solution:

Created Monday–Sunday auto date range dashboard.

---

# 🔮 Future Enhancements

- BigQuery integration  
- Power BI migration  
- Employee login-based dashboard  
- WhatsApp reminders  
- Apache Airflow ETL automation  
- Mobile App Reporting

---

# 📷 Dashboard Preview

![Dashboard](looker_1.jpeg)
![Employee Filter](looker_2.jpeg)
![Weekly View](looker_3.jpeg)
![Delayed Tasks](looker_4.jpeg)
![Progress](looker_5.jpeg)
![Insights](looker_6.jpeg)
---

# 👨‍💻 Author

*Girish Kumar*  
Data Analyst 

---

# ⭐ If you like this project, feel free to connect!
