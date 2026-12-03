# 🔄 Practice-Excel-3-Data-Transformation-Analysis-Tools

This repository is my hands-on practice collection for **Data Transformation & Analysis Tools in Excel**. It is Part 3 of my Excel learning series, where I practice the tools that help me clean, reshape, validate and analyze data. I am learning Data Analytics (target role: MIS Executive / Junior Data Analyst), and these tools are used in MIS and reporting work every day.

## 🖼️ Preview

![Excel Preview](excel-3-preview.png)

*The image above shows the sheet `3.1 - Flash Fill`: employee names combined into a full name and email domains separated from email addresses using Flash Fill.*

## 📁 File

| Detail | Info |
|---|---|
| File name | `3 Data Transformation & Analysis Tools.xlsx` |
| File link | [View / download the file](https://github.com/Ajayv867/Practice-Excel-3-Data-Transformation-Analysis-Tools/blob/d4b24b16c38f4387c29e373c126a178520a41941/3%20Data%20Transformation%20%26%20Analysis%20Tools.xlsx) |
| Total sheets | 16 (6 main lesson sheets + 10 supporting sheets) |

## 📚 Main Lesson Sheets

| Sheet | Topic | What I practiced |
|---|---|---|
| **3.1 - Flash Fill** | Flash Fill | Combined First Name and Last Name into a full name, and extracted the email domain (like `@gmail.com`) from email addresses |
| **3.2 - Text to Columns and Remov...** | Text to Columns | Split text such as `UserID` (`skillcr1_Joshua`) into separate columns using a separator, on about 1,000 employee records |
| **3.3 - Data Validation** | Data Validation | Created dropdown lists (for example City and Department) so only allowed values can be entered |
| **3.4 - What if Analysis Scenario** | What-If Analysis | Practiced Scenario Manager, Goal Seek and Data Table, including a loan EMI calculation with `PMT` |
| **3.5 - Group Ungroup and Subtotal** | Group & Subtotal | Grouped data and added subtotals of salary by city using `SUBTOTAL` |
| **3.6 - Assignment related Subtotal** | Assignment | Three tasks: split a comments column by a separator, get total fuel by flight number, and change text to UPPER / lower / Proper case using Flash Fill |

## 🗂️ Supporting Sheets

| Sheet | Used for |
|---|---|
| **Jan, Feb, Mar, Consolid** | Monthly employee data and one consolidated sheet that combines the three months (salary totals) |
| **Validation** | Product, Category and Godown lists used for dependent dropdown practice |
| **Subtotal** | City-wise salary data with `=SUBTOTAL(9, ...)` rows |
| **OTP1** | Flight on-time data with `=IF(F2>0,"LATE","ONTIME")` for assignment question 1 |
| **D-5** | Fuel data per flight number with `SUBTOTAL` for assignment question 2 |
| **User** | File names converted to Uppercase, Lowercase and Proper Case for assignment question 3 |
| **Power** | Practice of the `POWER` function (`=POWER(B2,B3)`) |

## 🧮 Key Formulas and Tools Used

| Formula / Tool | Purpose |
|---|---|
| **Flash Fill** | Automatically fill a pattern (full name, email domain, text case) from one or two examples |
| **Text to Columns** | Split one column into many using a separator |
| **Data Validation** | Allow only selected values using dropdown lists |
| `=PMT(J5/12,J6,-J4)` | Calculate monthly loan EMI |
| `=E5-(E5*F5)` | Price after discount |
| `=SUBTOTAL(9,D2:D4)` | Subtotal of a group (ignores other subtotals) |
| `=IF(F2>0,"LATE","ONTIME")` | Mark a flight as LATE or ONTIME |
| `=POWER(B2,B3)` | Raise a number to a power |
| **Scenario Manager / Goal Seek / Data Table** | Test "what if" cases without changing the original data |

## 🎯 Learning Goals

- Transform messy data into a clean format using Flash Fill and Text to Columns
- Prevent wrong data entry using Data Validation
- Test different outcomes using What-If Analysis
- Summarize grouped data with Subtotals
- Solve small real-world assignments (flight on-time and fuel data)

## 🚀 What's Next

More practice files will be added as I progress (Lookup formulas, Pivot Tables, Charts, Data Cleaning and more).

## ▶️ How to Use

1. Download the `.xlsx` file using the link above.
2. Open it in Microsoft Excel (or Google Sheets / LibreOffice).
3. Go through each sheet and try the technique yourself on the same data.

---

👤 **Author:** Ajay · [GitHub: Ajayv867](https://github.com/Ajayv867)
