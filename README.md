# Student Performance & Behavioral Analytics

An exploratory and inferential data analysis project examining what drives academic risk in students, using a dataset of 1,200 student records across 36 behavioral, psychological, and academic features.

---

## Dataset

**Source:** [Kaggle — Student Performance and Behavioral Analytics Dataset](https://www.kaggle.com/datasets/nawazkhan3251/student-performance-and-behavioral-analytics-dataset)

**Size:** 1,200 records × 36 features

The dataset is organised around five pillars:

| Pillar | Examples |
|--------|---------|
| Academic Profile & Performance | CGPA category, program stream, attendance, assignment completion |
| Behavioral & Study Habits | Daily study hours, productivity rating, focus duration, revision frequency |
| Psychological & Wellness | Stress level, sleep hours, energy level, screen time, procrastination |
| Career & Professional Outlook | Career goal clarity, career interest (AI/ML, Cybersecurity, etc.), projects/internships |
| External Life & Environment | Family expectations, financial constraints, external pressure |

**Target variable:** `performance_risk_level` — Low Risk / Moderate Risk / High Risk

---

## Project Structure

```
Student-Performance-Behavioral-Analytics/
├── Student_Performance.ipynb   # Main analysis notebook
└── README.md
```

---

## Notebook Contents

### 1. Data Loading & Descriptive Statistics
- Downloads dataset via `kagglehub`
- Inspects shape, column names, data types, and summary statistics
- Displays all unique categorical values

### 2. Distribution Visualisation
- Histograms with mean/median lines and skewness values for numerical features (`age`, `daily_productivity`, `energy_level`, `stress_level`, `routine_rating`)
- Pie charts showing the distribution of every categorical feature

### 3. Understanding the Problem
- Defines the target variable and its three risk classes
- Outlines research questions around motivation, career clarity, lifestyle, and feature importance

### 4. Inferential Statistics
Each test includes a markdown explanation (when to use, assumptions, hypotheses) followed by a worked example on the dataset.

| Test | Dataset Example |
|------|----------------|
| **Chi-Square (χ²)** | Is `gender` associated with `performance_risk_level`? |
| **Independent t-test** | Do Male vs Female students differ in `stress_level`? |
| **Paired t-test** | Did a simulated intervention change `energy_level`? |
| **One-Way ANOVA** | Does `daily_productivity` vary across `year_class` (5 groups)? |
| **Z-test** | Are High Risk students significantly more stressed than the population mean? |
| **F-test (Levene / Bartlett)** | Do Male vs Female students have equal variance in `daily_productivity`? |
| **Wilcoxon Signed-Rank** | Non-parametric before/after test with Shapiro-Wilk normality pre-check |

### 5. Regression Analysis
| Model | Target | Notes |
|-------|--------|-------|
| **Linear Regression** | `daily_productivity` (continuous) | sklearn + statsmodels OLS p-values, actual vs predicted plot |
| **Logistic Regression (Binary)** | High Risk vs Not High Risk | Coefficients as odds ratios, confusion matrix |
| **Ordinal Regression** | `performance_risk_level` (Low < Moderate < High) | Proportional odds model — respects category order |
| **Nominal (Multinomial) Logistic** | `performance_risk_level` (3 unordered classes) | Contrasts with ordinal to show the cost of ignoring order |

---

## Setup

**Requirements**

```bash
pip install kagglehub pandas numpy matplotlib scipy scikit-learn statsmodels seaborn
```

**Kaggle credentials**  
The notebook downloads data via `kagglehub`. You need a Kaggle account and API token configured:

1. Go to kaggle.com → Account → Create New Token → download `kaggle.json`
2. Place it at `~/.kaggle/kaggle.json` (Linux/Mac) or `%USERPROFILE%\.kaggle\kaggle.json` (Windows)

**Run**

Open `Student_Performance.ipynb` in Jupyter or VS Code and run all cells from top to bottom.

---

## Key Research Questions

- Does high **career goal clarity** correlate with stronger **study consistency**?
- Which **behavioral factors** (sleep, screen time, stress) are most influential in distinguishing risk levels?
- Can **lifestyle and wellness features** alone predict whether a student is at High Risk?
- How do **psychological barriers** differ between students pursuing technical vs management career paths?
