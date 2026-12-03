# 🗂️ Data

This folder holds the dataset used in the project: the raw file as downloaded, and the cleaned version produced by the notebook.

| File | What it is | Rows | Columns |
|---|---|:---:|:---:|
| 📥 [`healthcare_dataset.csv`](healthcare_dataset.csv) | **Raw data**, exactly as downloaded from Kaggle and never edited | 55,500 | 15 |
| 🧼 [`healthcare_data_cleaned.csv`](healthcare_data_cleaned.csv) | **Cleaned data**, written at the end of pre-processing. The analysis starts from this file | 54,966 | 24 |
| 📗 [`healthcare_data_cleaned.xlsx`](healthcare_data_cleaned.xlsx) | The same cleaned data as an Excel file | 54,966 | 24 |

**Source:** [Healthcare Dataset on Kaggle](https://www.kaggle.com/datasets/prasad22/healthcare-dataset)
**What a row is:** one hospital admission of one patient
**Period covered:** May 2019 to May 2024

---

## 🔄 Raw data against cleaned data

| Measure | Raw data | Cleaned data |
|---|---|---|
| Rows | 55,500 | 54,966 (534 duplicates removed) |
| Columns | 15 | 24 (9 new columns added) |
| Missing values | 0 | 0 |
| Duplicate rows | 534 | 0 |
| Negative bills | 108 | 0 |
| Date columns | Text | Datetime |
| Patient and doctor names | Random capitals, titles and suffixes | Proper case, no titles |
| Hospital names | Commas and a stray "and" in 37.3% of rows | Clean |
| Age Group and Stay Category | Not present | Added |

---

## 📖 The 15 original columns

| Column | Type | What it holds | Values / range |
|---|---|---|---|
| `Name` | Text | Patient name | Capitalisation was inconsistent in the raw file |
| `Age` | Integer | Age in years | 13 to 89 |
| `Gender` | Text | Patient gender | Female, Male |
| `Blood Type` | Text | Blood group | A+, A-, AB+, AB-, B+, B-, O+, O- |
| `Medical Condition` | Text | Condition the patient was admitted for | Arthritis, Asthma, Cancer, Diabetes, Hypertension, Obesity |
| `Date of Admission` | Date | Day of admission | May 2019 to May 2024 |
| `Doctor` | Text | Doctor in charge | About 40,000 different names |
| `Hospital` | Text | Hospital of admission | About 40,000 different names |
| `Insurance Provider` | Text | Insurance company | Aetna, Blue Cross, Cigna, Medicare, UnitedHealthcare |
| `Billing Amount` | Decimal | Amount billed for the stay | About 9 to 52,764 after cleaning |
| `Room Number` | Integer | Room assigned | 101 to 500 |
| `Admission Type` | Text | How the patient was admitted | Elective, Emergency, Urgent |
| `Discharge Date` | Date | Day of discharge | Stays last 1 to 30 days |
| `Medication` | Text | Medicine prescribed | Aspirin, Ibuprofen, Lipitor, Paracetamol, Penicillin |
| `Test Results` | Text | Outcome of the medical tests | Abnormal, Inconclusive, Normal |

---

## ➕ The 9 columns added during cleaning (cleaned files only)

| Column | What it shows |
|---|---|
| `Length of Stay (Days)` | Days between admission and discharge (1 to 30) |
| `Admission Year` | Year of admission |
| `Admission Quarter` | Quarter of the year (Q1 to Q4) |
| `Admission Month` | Month name |
| `Admission Day` | Weekday name |
| `Billing Per Day` | Billing amount divided by length of stay |
| `Age Group` | Adolescent (13-19), Young Adult (20-34), Middle-Aged Adult (35-49), Older Adult (50-64), Senior (65 and above) |
| `Billing Category` | Low, Medium or High bill |
| `Stay Category` | Short (1-7 days), Moderate (8-14), Long (15-21), Extended (22-30) |

---

> ℹ️ The raw file is kept unchanged so the cleaning steps in the notebook can be repeated from the start.
