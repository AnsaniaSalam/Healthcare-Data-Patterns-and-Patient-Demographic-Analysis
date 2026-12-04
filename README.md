<!-- BANNER -->
<p align="center">
  <img src="Images/banner.svg" width="100%" alt="Healthcare Data Patterns and Patient Demographic Analysis" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pduration=2500&duration=3500&pause=900&color=1565C0&center=true&vCenter=true&width=760&lines=Clean+%E2%86%92+Explore+%E2%86%92+Visualise+%E2%86%92+Report;Hospital+admissions+%C2%B7+Billing+%C2%B7+Patient+demographics;16+charts+%C2%B7+16+key+findings" alt="typing" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=plotly&logoColor=white" />
  <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white" />
  <img src="https://img.shields.io/badge/Kaleido-1565C0?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenPyXL-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Domain-Healthcare-0D3B66?style=flat-square" />
  <img src="https://img.shields.io/badge/Dataset-Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white" />
  <img src="https://img.shields.io/badge/Status-Completed-2ea44f?style=flat-square" />
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=flat-square" />
</p>

<p align="center">🏥 &nbsp; ⚕️ &nbsp; 🩺 &nbsp; 💉 &nbsp; 🧬 &nbsp; 📊</p>

---

## 📌 About the Project

This project analyses **55,500 hospital admission records** to find out what shapes patient numbers, billing and length of stay. It follows the full path of a data analysis: loading and checking the raw data, cleaning it step by step, exploring it with numbers, drawing **16 charts** with Matplotlib, Seaborn and Plotly, and finishing with a written report of findings, recommendations and limitations.

> [!NOTE]
> 💡 **The questions behind it:** Who are the patients? What does a stay cost? Do the condition, insurer, admission type, medication or age change the bill? Do admissions follow a pattern over time?

<p align="center">
  <img src="https://img.shields.io/badge/55%2C500-raw%20records-0D3B66?style=for-the-badge" />
  <img src="https://img.shields.io/badge/54%2C966-after%20cleaning-1565C0?style=for-the-badge" />
  <img src="https://img.shields.io/badge/24-columns%20after%20cleaning-1E88E5?style=for-the-badge" />
  <img src="https://img.shields.io/badge/16-charts-42A5F5?style=for-the-badge" />
  <img src="https://img.shields.io/badge/16-key%20findings-E57373?style=for-the-badge" />
</p>

---

## 🔄 How the Project Flows

```mermaid
flowchart LR
    A[📥 Load raw CSV] --> B[🧹 Clean in 15 steps]
    B --> C[🔢 Explore with numbers]
    C --> D[📊 16 charts]
    D --> E[🔑 Findings and report]
    style A fill:#0D3B66,color:#fff,stroke:none
    style B fill:#1565C0,color:#fff,stroke:none
    style C fill:#1E88E5,color:#fff,stroke:none
    style D fill:#42A5F5,color:#fff,stroke:none
    style E fill:#90CAF9,color:#0D3B66,stroke:none
```

---

## 🗂️ The Dataset

The data is the [Healthcare Dataset on Kaggle](https://www.kaggle.com/datasets/prasad22/healthcare-dataset). Each row is one admission of one patient, from **May 2019 to May 2024**.

- 🟦 **Patient:** name, age (13 to 89), gender, blood type
- 🟦 **Clinical:** medical condition (6), medication (5), test result, doctor
- 🟦 **Admission:** admission and discharge dates, admission type (Elective, Urgent, Emergency), room number, hospital
- 🟦 **Financial:** insurance provider (5) and billing amount

The raw file, the cleaned CSV and the cleaned Excel file are in the [`Data`](Data/) folder, with a full column guide in [`Data/README.md`](Data/README.md).

---

## 🧹 Data Cleaning

The raw file had **no missing values**, but it was far from clean. Almost every record needed some tidying, so the cleaning was done in **15 steps** and every change was written to a cleaning log.

- ✍️ **99.9%** of patient names had random capitals (for example `Bobby JacksOn`) → converted to proper case
- 🏥 **37.3%** of hospital names had a stray comma or a leading or trailing "and" → removed
- 🏷️ **4%** of doctor names and **3.8%** of patient names carried a title or suffix (Dr., MD, Mr., Jr.) → removed
- ♻️ **534** exact duplicate rows → removed, leaving **54,966** rows
- ➖ **108** negative bills → converted to positive
- 📅 Two date columns stored as text → converted to dates
- ➕ **9 new columns** created: length of stay, year, quarter, month, weekday, billing per day, age group, billing category and stay category

### 📦 Outlier check

Outliers were checked with the IQR method, first with numbers and then with box plots.

> [!TIP]
> ✅ **No outliers were found** in age, billing amount, room number or length of stay, so nothing was capped or removed.

<p align="center">
  <img src="Images/00_outlier_boxplots.png" alt="Outlier check using box plots" width="100%" />
</p>

---

## 🔢 Exploratory Data Analysis

Before any chart was drawn, the data was explored with numbers only, in **12 analyses**:

- 🔹 **Univariate:** summary statistics and shape of age, billing and stay; counts and shares of every category; admissions by year, quarter, month and weekday
- 🔷 **Bivariate:** correlations between the numeric columns; group summaries for every category; how far each group average sits from the overall average; cross-tabulations
- 💠 **Multivariate:** pivot tables; condition by age group summary; correlation matrix with derived columns; billing per day against length of stay; a profile of each billing category

---

## 📊 Visualizations

Sixteen charts, drawn with **Matplotlib**, **Seaborn** and **Plotly** in one blue colour theme. Each chart in the notebook has its findings written underneath it.

### 🎨 Static charts (Matplotlib and Seaborn)

<table>
<tr>
<td width="50%"><img src="Images/01_distributions.png" alt="Chart 1" /><br /><sub><b>Chart 1:</b> Distribution of age, billing amount and length of stay</sub></td>
<td width="50%"><img src="Images/02_category_shares.png" alt="Chart 2" /><br /><sub><b>Chart 2:</b> How admissions split by type, test result and insurer</sub></td>
</tr>
<tr>
<td width="50%"><img src="Images/03_condition_bloodtype_counts.png" alt="Chart 3" /><br /><sub><b>Chart 3:</b> Patients by medical condition and blood type</sub></td>
<td width="50%"><img src="Images/04_box_violin.png" alt="Chart 4" /><br /><sub><b>Chart 4:</b> Billing by condition and stay length by admission type</sub></td>
</tr>
<tr>
<td width="50%"><img src="Images/05_admissions_over_time.png" alt="Chart 5" /><br /><sub><b>Chart 5:</b> Admissions over time, by month and by weekday</sub></td>
<td width="50%"><img src="Images/06_pivot_heatmaps.png" alt="Chart 6" /><br /><sub><b>Chart 6:</b> Billing and stay length across two categories at once</sub></td>
</tr>
<tr>
<td width="50%"><img src="Images/07_correlation_heatmaps.png" alt="Chart 7" /><br /><sub><b>Chart 7:</b> Correlation heatmaps</sub></td>
<td width="50%"><img src="Images/08_scatter_plots.png" alt="Chart 8" /><br /><sub><b>Chart 8:</b> Age against billing, and stay length against cost per day</sub></td>
</tr>
<tr>
<td width="50%"><img src="Images/09_point_plots.png" alt="Chart 9" /><br /><sub><b>Chart 9:</b> Average billing by age group and admission year</sub></td>
<td width="50%"><img src="Images/10_pairplot.png" alt="Chart 10" /><br /><sub><b>Chart 10:</b> Pairplot of age, billing amount and length of stay</sub></td>
</tr>
<tr>
<td width="50%"><img src="Images/11_total_billing_by_condition.png" alt="Chart 11" /><br /><sub><b>Chart 11:</b> Patients and billing by condition and age group</sub></td>
<td width="50%"><img src="Images/12_average_bill_condition_medication.png" alt="Chart 12" /><br /><sub><b>Chart 12:</b> Average bill by condition and by medication</sub></td>
</tr>
</table>

### 🖱️ Interactive charts (Plotly)

> [!NOTE]
> These four charts are interactive in Jupyter (hover, zoom, filter). On GitHub they show as static images.

<table>
<tr>
<td width="50%"><img src="Images/13_admission_mix_stacked_bar.png" alt="Chart 13" /><br /><sub><b>Chart 13:</b> Admission type mix within each condition</sub></td>
<td width="50%"><img src="Images/14_sunburst.png" alt="Chart 14" /><br /><sub><b>Chart 14:</b> Condition, admission type and test result hierarchy</sub></td>
</tr>
<tr>
<td width="50%"><img src="Images/15_monthly_admissions_line.png" alt="Chart 15" /><br /><sub><b>Chart 15:</b> Monthly admissions by admission type</sub></td>
<td width="50%"><img src="Images/16_total_vs_daily_bill.png" alt="Chart 16" /><br /><sub><b>Chart 16:</b> Total bill against bill per day by length of stay</sub></td>
</tr>
</table>

---

## 🔑 Key Findings

The notebook lists **16 findings**, each with its evidence and the chart that shows it. These are the main ones.

<img src="https://img.shields.io/badge/👥%20THE%20PATIENTS-0D3B66?style=for-the-badge" alt="The patients" />

- ⚖️ **A balanced mix.** Male and female patients are 50.02% and 49.98%. The six conditions, five insurers and three admission types are each split almost equally.
- 👴 **Seniors are the largest group.** Patients aged 65 and above are **30.8%** of all patients (16,923) and the biggest group in every condition. Part of this is because their age band is wider than the others.
- 📊 **No typical patient.** Age, billing amount and length of stay are spread evenly, not clustered around an average.

```mermaid
%%{init: {"theme":"base","themeVariables":{"pie1":"#0D3B66","pie2":"#1565C0","pie3":"#1E88E5","pie4":"#42A5F5","pie5":"#90CAF9","pieTitleTextColor":"#0D3B66","pieSectionTextColor":"#ffffff","pieLegendTextColor":"#0D3B66"}}}%%
pie showData title Patients by age group
    "Senior (65+)" : 16923
    "Older Adult (50-64)" : 12288
    "Middle-Aged Adult (35-49)" : 12154
    "Young Adult (20-34)" : 11924
    "Adolescent (13-19)" : 1677
```

<img src="https://img.shields.io/badge/💰%20BILLING%20AND%20COST-1565C0?style=for-the-badge" alt="Billing and cost" />

- 💵 **The bill does not depend on the length of stay.** The average bill stays between 24,827 and 26,250 for every stay from 1 to 30 days, and the correlation between bill and stay is **-0.005**. As a result the median bill per day falls from **25,184** for a 1-day stay to **843** for a 30-day stay, about 30 times lower. This is the most important pattern in the data.
- 🩺 **Little difference between conditions.** Diabetes brings in the most billing (236.5 million) and Cancer the least (229.9 million), a gap of only 2.8%. Obesity has the highest average bill (25,807) and Cancer the lowest (25,155).
- 🚑 **Emergency is not billed more.** The average bill is 25,507 for Emergency and 25,615 for Elective admissions.
- 🏦 **Insurer, medication, gender and test result do not change the bill** either. All averages sit within about 3% of the overall average (25,546).

```mermaid
%%{init: {"theme":"base","themeVariables":{"pie1":"#0D3B66","pie2":"#1565C0","pie3":"#1E88E5","pie4":"#42A5F5","pie5":"#90CAF9","pie6":"#BBDEFB","pieTitleTextColor":"#0D3B66","pieSectionTextColor":"#0D3B66","pieLegendTextColor":"#0D3B66"}}}%%
pie showData title Total billing by condition (millions)
    "Diabetes" : 236.5
    "Obesity" : 236.0
    "Arthritis" : 235.2
    "Hypertension" : 233.4
    "Asthma" : 233.2
    "Cancer" : 229.9
```

<img src="https://img.shields.io/badge/📅%20OVER%20TIME-1E88E5?style=for-the-badge" alt="Over time" />

- 📆 **Steady demand.** Admissions average about **917 a month**, with a mild rise in July and August and a dip in February.
- 🔍 **One unusual month.** February 2022 has only 772 admissions, about 3.5 standard deviations below the monthly average.
- 🗓️ **No weekday effect.** Admissions range only from 7,781 on Monday to 7,913 on Tuesday.

<img src="https://img.shields.io/badge/🔗%20RELATIONSHIPS-42A5F5?style=for-the-badge" alt="Relationships" />

- ❌ **No numeric correlations.** Age, billing amount, length of stay and room number all have correlations between -0.005 and 0.008 with each other.
- 🧩 **Categories are independent.** A patient's condition does not predict their test result or how they were admitted, and a high bill does not go with an older, longer-staying or emergency patient.

> [!IMPORTANT]
> 📌 **The main result:** none of the recorded factors drives the bill. Whatever makes one bill higher than another is not captured in this data.

---

## 💡 Recommendations

> [!TIP]
> Written for hospital management, based on the findings above.

1. 💰 **Review flat billing for long stays.** A 30-day stay is billed the same as a 1-day stay, so a per-day part or a long-stay price tier is worth considering.
2. 🚑 **Review emergency pricing.** Emergency care is billed like elective care, although it usually needs more staff and resources.
3. 👴 **Build services around Seniors.** They are about 3 in 10 patients and the largest group in every condition.
4. 🩺 **Grow chronic-care programmes** for Diabetes, Arthritis and Obesity, which are among the biggest patient groups and earners.
5. 🗓️ **Staff by season, not by weekday.** Add staff in July and August and use February for training and leave.
6. 🔎 **Find out what happened in February 2022.**
7. 🗂️ **Fix record keeping.** Give every patient and doctor a unique ID, record a reason for every negative bill, and record the procedure, severity and ICU days of each admission.

---

## ⚠️ Limitations

> [!WARNING]
> These limits come from how the data is recorded, and they are the first things to improve.

- 🆔 **No patient ID**, so repeat visits and readmissions cannot be tracked.
- 🏥 **Hospital and doctor entered as free text**, with about 40,000 different values each, so they cannot be compared.
- 💊 **No cost drivers recorded** (procedure, severity, ICU days, treatment), so the data cannot explain why a bill is high or low.
- 🧾 **One billing amount per admission**, with no itemised breakdown and no cost data, so profit cannot be measured.
- ➖ **Negative bills have no recorded reason.** They were treated as sign errors, which is an assumption.
- ✍️ **No data entry standards.** Names, hospitals and titles were typed inconsistently in nearly every row.
- 📅 **Partial years.** 2019 and 2024 are incomplete.
- 📏 **No formal statistical tests.** Differences were judged by size and correlation, and the analysis cannot show cause and effect.

---

## ✅ Conclusion

After a thorough cleaning, the analysis shows a hospital whose patients, conditions and admissions are spread evenly, with a Senior group that is the largest in every condition. **The bill itself is flat:** it is the same for a 1-day and a 30-day stay and does not move with the condition, insurer, admission type, medication, gender, test result or age. The biggest gap is in the records, which cannot follow individual patients or explain cost, so better record keeping is the first step to finding out what really drives billing.

---

## 📂 Repository Structure

Every name below is a link to that file or folder.

<pre>
📦 Healthcare-Data-Patterns-and-Patient-Demographic-Analysis/
│
├── 📓 <a href="Healthcare%20Data%20Patterns%20%26%20Patient%20Demographic%20Analysis.ipynb">Healthcare Data Patterns &amp; Patient Demographic Analysis.ipynb</a>   ← full analysis
├── 📘 <a href="README.md">README.md</a>                                                    ← this file
├── 📜 <a href="LICENSE">LICENSE</a>                                                      ← MIT License
│
├── 📁 <a href="Data/">Data/</a>
│   ├── 📘 <a href="Data/README.md">README.md</a>                          ← column guide
│   ├── 📥 <a href="Data/healthcare_dataset.csv">healthcare_dataset.csv</a>             ← raw data (55,500 rows)
│   ├── 🧼 <a href="Data/healthcare_data_cleaned.csv">healthcare_data_cleaned.csv</a>        ← cleaned data (54,966 rows)
│   └── 📗 <a href="Data/healthcare_data_cleaned.xlsx">healthcare_data_cleaned.xlsx</a>       ← cleaned data as Excel
│
└── 📁 <a href="Images/">Images/</a>
    ├── 📘 <a href="Images/README.md">README.md</a>                        ← chart index
    ├── 🎨 <a href="Images/banner.svg">banner.svg</a>                       ← title banner of this README
    ├── 📦 <a href="Images/00_outlier_boxplots.png">00_outlier_boxplots.png</a>
    ├── 📊 <a href="Images/01_distributions.png">01_distributions.png</a>
    ├── 📊 <a href="Images/02_category_shares.png">02_category_shares.png</a>
    ├── 📊 <a href="Images/03_condition_bloodtype_counts.png">03_condition_bloodtype_counts.png</a>
    ├── 📊 <a href="Images/04_box_violin.png">04_box_violin.png</a>
    ├── 📊 <a href="Images/05_admissions_over_time.png">05_admissions_over_time.png</a>
    ├── 📊 <a href="Images/06_pivot_heatmaps.png">06_pivot_heatmaps.png</a>
    ├── 📊 <a href="Images/07_correlation_heatmaps.png">07_correlation_heatmaps.png</a>
    ├── 📊 <a href="Images/08_scatter_plots.png">08_scatter_plots.png</a>
    ├── 📊 <a href="Images/09_point_plots.png">09_point_plots.png</a>
    ├── 📊 <a href="Images/10_pairplot.png">10_pairplot.png</a>
    ├── 📊 <a href="Images/11_total_billing_by_condition.png">11_total_billing_by_condition.png</a>
    ├── 📊 <a href="Images/12_average_bill_condition_medication.png">12_average_bill_condition_medication.png</a>
    ├── 🖱️ <a href="Images/13_admission_mix_stacked_bar.png">13_admission_mix_stacked_bar.png</a>
    ├── 🖱️ <a href="Images/14_sunburst.png">14_sunburst.png</a>
    ├── 🖱️ <a href="Images/15_monthly_admissions_line.png">15_monthly_admissions_line.png</a>
    └── 🖱️ <a href="Images/16_total_vs_daily_bill.png">16_total_vs_daily_bill.png</a>
</pre>

---

## 🧰 Skills and Concepts Used

`pandas` · `NumPy` · data cleaning · text standardising · duplicate and missing-value checks · outlier detection (IQR) · feature creation with `pd.cut` · `groupby` · pivot tables · cross-tabulation · correlation · `Matplotlib` · `Seaborn` · `Plotly` · writing findings and recommendations

---

## 🚀 Running the Project

1. **Clone the repository**
   ```bash
   git clone https://github.com/AnsaniaSalam/Healthcare-Data-Patterns-and-Patient-Demographic-Analysis.git
   cd Healthcare-Data-Patterns-and-Patient-Demographic-Analysis
   ```
2. **Install the libraries**
   ```bash
   pip install pandas numpy matplotlib seaborn plotly kaleido openpyxl jupyter
   ```
3. **Put `healthcare_dataset.csv` from the `Data` folder in the same folder as the notebook.** The notebook reads the file from its own folder.
4. **Open the notebook** and run the cells from top to bottom.
   ```bash
   jupyter notebook
   ```

> [!NOTE]
> Plotly charts are interactive in Jupyter. On GitHub they show as static images.

---

## 👩‍💻 Author

<p align="center">
  <b>Ansania Salam</b><br />
  <sub>Data Analytics · Clinical Data Programmer · Healthcare Analyst · Life Science R&amp;D</sub><br /><br />
  <a href="https://www.linkedin.com/in/ansania-salam">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="https://github.com/AnsaniaSalam">
    <img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white" />
  </a>
</p>

## 📜 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

<p align="center">
  <b>🙏 Thank you for visiting this project.</b><br />
  <sub>Questions, feedback and suggestions are always welcome. If you found it useful, a ⭐ on the repository is much appreciated.</sub>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:42A5F5,50:1565C0,100:0D3B66&height=100&section=footer" alt="footer" />
</p>
