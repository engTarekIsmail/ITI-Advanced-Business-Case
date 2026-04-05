# 🎓 ITI Advanced Business Case — Student Outcomes Analysis

> End-to-end EDA & business intelligence analysis on a cohort-based tech training program across Egyptian governorates (2022–2025).

---

## 📌 Project Overview

This project analyzes student data from a tech training program operating across multiple Egyptian governorates. The dataset covers **admission cohorts from January 2022 to September 2025** and includes information on attendance, exam performance, freelancing income, employment outcomes, certifications, and more.

The goal is to answer 10 key business questions across five domains: **Placement, Freelancing, Operations, Program Design, and KPI Dashboards**.

---

## 🗂️ Repository Structure

```
egypt-training-analysis/
│
├── data/
│   └── iti_advanced_business_case.csv        # Dataset
│
├── analysis.ipynb          # Full analysis — all 10 business questions
│
├── requirements.txt
└── README.md
```

---

## ❓ Business Questions Answered

### 1. Placement & Readiness
| # | Question |
|---|----------|
| Q1 | Which **tracks** have the highest placement rate (Intern / Part-time / Full-time)? |
| Q2 | What is the **relationship** between attendance rate and exam scores? |
| Q3 | What **attendance threshold** best predicts graduation? |

### 2. Freelancing & Certifications
| # | Question |
|---|----------|
| Q4 | Do **certificates** correlate with freelancing income? |
| Q5 | Which **certificate providers** appear most among high earners? |

### 3. Operations & Quality
| # | Question |
|---|----------|
| Q6 | Which cohorts / governorates show higher **dropout rates** or **warnings**? |
| Q7 | **Data quality check**: missing values %, duplicate students, outliers |

### 4. Program Design
| # | Question |
|---|----------|
| Q8 | Are `projects_delivered` a stronger predictor of **employment** than exam scores? |
| Q9 | What is the **optimal track mix** for future cohorts to maximize employment? |

### 5. KPI Dashboards
| # | Question |
|---|----------|
| Q10 | KPIs by track: Graduation Rate, Employment Rate, Avg Exam, Avg Attendance, Freelancers %, Avg Freelance Income |

---

## 📊 Dataset — Data Dictionary

| Column | Type | Description |
|--------|------|-------------|
| `student_id` | int | Unique student identifier |
| `full_name` | str | Student full name (Egyptian) |
| `gender` | str | M / F |
| `age` | int | Age 18–40 |
| `governorate` | str | Egyptian governorate |
| `admission_cohort` | date | Monthly cohort start (2022-01 → 2025-09) |
| `track` | str | Learning track |
| `attendance_rate` | float | Fraction of sessions attended [0, 1] |
| `sessions_attended` | int | Sessions the student attended |
| `total_sessions` | int | Total available sessions |
| `exams_score` | float | Exam score 0–100 |
| `certificates_count` | int | Number of certificates earned |
| `certificate_providers` | str | Comma-separated providers |
| `freelancing_income_usd_total` | float | Total freelancing income (log-normal, sparse) |
| `freelancing_income_usd_monthly_est` | float | Monthly income estimate (if freelancing) |
| `projects_delivered` | int | Projects delivered during/after program |
| `employment_status` | str | Unemployed / Intern / Freelancer / Part-time / Full-time / Further Study |
| `internship_company` | str | Company name (if employed) |
| `mentor_name` | str | Assigned mentor |
| `warnings_count` | int | Disciplinary / attendance warnings |
| `dropout_flag` | int | 1 = dropped out |
| `graduated_flag` | int | 1 = graduated |
| `graduation_date` | date | Graduation date (if graduated) |

---

## ⚙️ Setup & Usage

### 1. Clone the repo
```bash
git clone https://github.com/your-username/egypt-training-analysis.git
cd egypt-training-analysis
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Open the notebook
```bash
jupyter notebook analysis.ipynb
```

---

## 📦 Requirements

```
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
scipy
```

---

## 📈 Key Findings (Summary)

- **Graduation Rate** and **Employment Rate** vary significantly by track — see Q1 and Q10.
- An **attendance threshold of ~75%** shows the strongest association with graduation outcomes (Q3).
- **Projects delivered** outperform exam scores as an employment predictor (Q8).
- Specific **certificate providers** cluster among top freelance earners (Q5).
- Several cohorts and governorates show elevated dropout risk (Q6).

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you'd like to change.

---

## 📄 License

This project is for educational and analytical purposes. Student data is anonymized / synthetic.
