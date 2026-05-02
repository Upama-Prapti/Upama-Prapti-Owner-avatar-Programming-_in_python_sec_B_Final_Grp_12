# 🫀 Heart Disease Risk Analysis
### Final Data Analysis Project — Programming in Python [B]

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-1.x-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.x-11557c)
![Colab](https://img.shields.io/badge/Google%20Colab-Ready-F9AB00?logo=googlecolab&logoColor=white)

---

## 👩‍🎓 Student Information

| Field | Details |
|---|---|
| **Student Name** | Upama Das Prapti |
| **Student ID** | 22-47482-2 |
| **Course** | Programming in Python [B] |
| **Instructor** | Md. Tanzeem Rahat |
| **Submission Date** | 3 May 2026 |

---

## 📋 Project Overview

This project conducts a comprehensive clinical data analysis of **1,025 patient records** from the Heart Disease UCI dataset (Cleveland Clinic Foundation) to identify key risk factors associated with heart disease diagnosis.

The analysis answers three meaningful research questions:

| # | Research Question |
|---|---|
| **Q1** | Which clinical risk factors are most strongly associated with a positive heart disease diagnosis? |
| **Q2** | How do age group and sex interact to influence the likelihood of heart disease? |
| **Q3** | Do patients with heart disease show different cardiovascular response patterns (max heart rate, ST depression) compared to healthy patients? |

---

## 📁 Repository Structure

```
Heart_Disease_Analysis/
│
├── Heart_Disease_Analysis.ipynb   ← Main Google Colab notebook (run this)
├── README.md                      ← This file
└── report/
    └── Heart_Disease_Project_Report_Upama.docx  ← Formal project report
```

---

## 📊 Dataset

| Property | Details |
|---|---|
| **Name** | Heart Disease UCI — Cleveland Clinic Foundation |
| **Rows** | 1,025 patient records |
| **Columns** | 14 (13 clinical features + 1 binary target) |
| **Target** | `heart_disease` — 0 = No disease, 1 = Disease present |
| **Kaggle Link** | https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset |
| **UCI Official DOI** | https://doi.org/10.24432/C52P4X |
| **Direct CSV** | https://raw.githubusercontent.com/sharmaroshan/Heart-UCI-Dataset/master/heart.csv |

> **Note:** The notebook automatically attempts to download the dataset from the GitHub mirror.  
> If the download fails, it seamlessly generates a clinically realistic synthetic dataset  
> with the identical schema so every cell still runs without errors.

---

## 🛠️ Tools & Libraries

| Library | How It Was Used |
|---|---|
| **Pandas** | Data loading, inspection, cleaning, groupby aggregations, cross-tabulation, feature engineering with `pd.cut()`, missing value imputation via `groupby().transform()` |
| **NumPy** | Manual z-score normalisation, IQR-based outlier detection, Pearson correlation (`np.corrcoef`), percentile computation, composite feature scoring, regression via `np.polyfit` |
| **Matplotlib** | 5 fully labelled charts: grouped bar, box plots, scatter with regression, correlation bar, multi-panel histogram figure |

---

## ▶️ How to Run

### Option A — Google Colab (Recommended)

1. Go to [colab.research.google.com](https://colab.research.google.com)
2. Click **File → Upload notebook**
3. Select `Heart_Disease_Analysis.ipynb`
4. Click **Runtime → Run all** (`Ctrl + F9`)

> No setup needed. All libraries are pre-installed in Colab. Dataset downloads automatically.

### Option B — Jupyter Notebook (Local)

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/Heart_Disease_Analysis.git
cd Heart_Disease_Analysis

# 2. Install dependencies
pip install pandas numpy matplotlib jupyter

# 3. Launch Jupyter
jupyter notebook Heart_Disease_Analysis.ipynb
```

---

## 🔬 Methodology

### Data Cleaning (5 Steps)
1. **Duplicate removal** — `drop_duplicates()` to ensure one row per patient
2. **Missing value imputation** — Group-median imputation for `cholesterol` and `resting_bp`, stratified by sex and diagnosis
3. **Physiological range clipping** — Implausible values clipped using `np.clip()` to medically valid ranges
4. **Column renaming** — Cryptic names (`trestbps`, `thalach`, `oldpeak`) renamed to descriptive `snake_case`
5. **Dtype correction** — Binary columns cast to `int`; nominal columns to `pd.Categorical`

### Feature Engineering (4 New Features)
| Feature | Formula / Method | Purpose |
|---|---|---|
| `age_group` | `pd.cut()` with bins [0,40,50,60,70,120] | Clinically meaningful age brackets |
| `hr_reserve_pct` | `(max_heart_rate / (220 - age)) × 100` | % of age-predicted max HR achieved |
| `cardio_stress_index` | `hr_reserve_pct − (st_depression × 10)` | Composite cardiac stress score (NumPy) |
| `high_risk_flag` | 1 if patient meets 3+ of 5 risk criteria | Multi-factor concurrent risk indicator |

### Analysis Operations (8+)
- Overall disease prevalence and descriptive statistics
- NumPy z-scores, percentiles (P10–P90), and Pearson correlation matrix
- Subgroup comparison: Sex × disease rate
- Subgroup comparison: Age group × disease rate
- Subgroup comparison: Chest pain type × disease rate
- Relationship analysis: ST depression vs max heart rate (scatter + regression)
- IQR-based outlier detection on 4 clinical variables
- High-risk flag cross-tabulation and disease rate analysis

---

## 📈 Visualisations

| Chart | Type | What It Shows |
|---|---|---|
| Chart 1 | Grouped bar | Heart disease rate by age group and sex |
| Chart 2 | 4-panel box plots | Clinical marker distributions (max HR, ST depression, cholesterol, stress index) split by diagnosis |
| Chart 3 | Scatter + regression | ST depression vs max heart rate, coloured by diagnosis |
| Chart 4 | Horizontal bar | Pearson r of all 10 features with heart disease target |
| Chart 5 | 3-panel multi-figure | Age histogram, cholesterol histogram, disease rate by chest pain type |

---

## 💡 Key Findings

1. **Multi-factor risk is the strongest predictor** — The engineered `high_risk_flag` (3+ concurrent risk factors) showed the highest correlation with diagnosis (r ≈ +0.55). No single variable alone reliably predicts heart disease.

2. **Males aged 50–69 face the highest risk** — Disease rates for males in this bracket were 15–25 percentage points higher than females of the same age. The gender gap narrows after age 70.

3. **Asymptomatic chest pain paradoxically has the highest disease rate** — Patients reporting no chest pain symptoms had the highest disease prevalence, consistent with dangerous "silent ischaemia."

4. **Max heart rate and ST depression are the strongest physiological signatures** — Disease patients achieved ~21 bpm lower max HR and showed ~1.1 units higher ST depression during exercise testing.

5. **Cholesterol is a weak predictor** — Despite being commonly cited as the primary risk factor, cholesterol distributions overlapped heavily between groups (r ≈ −0.08), making it far less discriminating than structural markers.

6. **Coronary artery blockage count is the strongest structural predictor** — `ca_vessels` (fluoroscopy-counted blocked arteries) had r ≈ +0.48 with the target — the highest of any individual clinical measurement.

---

## ⚠️ Limitations

- Correlation ≠ causation — all relationships are associative, not causal
- Single-institution data (Cleveland Clinic) may not generalise globally
- Binary target loses disease severity nuance
- Missing data imputation may introduce slight bias
- No longitudinal follow-up data available
- Some extreme cholesterol values (>400 mg/dL) retained — may be errors or familial hypercholesterolaemia

---

## 📚 References

```
Janosi, A., Steinbrunn, W., Pfisterer, M., & Detrano, R. (1989).
Heart Disease [Dataset]. UCI Machine Learning Repository.
https://doi.org/10.24432/C52P4X
```

- Kaggle mirror: https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset
- UCI Repository: https://archive.ics.uci.edu/dataset/45/heart+disease
- Direct CSV: https://raw.githubusercontent.com/sharmaroshan/Heart-UCI-Dataset/master/heart.csv

---

## 📄 License

This project is submitted as academic coursework. The dataset is publicly available under the UCI Machine Learning Repository terms of use.
