# Student Performance & Behavioral Analytics

A data analysis project bridging traditional academic metrics with behavioral psychology, wellness, and career development indicators to predict student academic risk.

---

## About the Dataset

**Source:** [Kaggle — Student Performance and Behavioral Analytics Dataset](https://www.kaggle.com/datasets/nawazkhan3251/student-performance-and-behavioral-analytics-dataset)  
**Size:** 1,200 records × 36 features  
**Type:** Hybrid educational survey dataset — authentic responses combined with statistically modeled records

This dataset provides a comprehensive 360-degree view of student life, specifically designed for **student academic risk prediction**, **learning analytics**, and **educational data mining**. It focuses on the Motivation-Performance Link, Career Development, and Explainable AI (XAI) applications.

### Five Pillars

| Pillar | What It Captures |
|--------|-----------------|
| **Academic Profile & Performance** | CGPA categories, program streams (BCA, BTech, BBA, BSc Cybersecurity, etc.), attendance percentage, assignment completion frequency |
| **Behavioral & Study Habits** | Daily study hours, productivity ratings, focus duration, revision frequency, study consistency |
| **Psychological & Wellness** | Stress levels, sleep hygiene, energy patterns, screen time distractions, internal barriers (e.g. procrastination) |
| **Career & Professional Outlook** | Career goal clarity, interests (AI/ML, Cyber Security, Digital Marketing, etc.), engagement in projects, internships, certifications, hackathons |
| **External Life & Environment** | Family expectations, financial constraints, health-related challenges |

### Target Variable — `performance_risk_level`

| Level | Description |
|-------|-------------|
| **Low Risk** | Consistent study habits, high wellness scores, clear professional goals |
| **Moderate Risk** | Performing adequately but showing rising stress, inconsistent routines, or shifting career focus |
| **High Risk** | Significant psychological barriers or external pressures heavily impacting academic sustainability |

---

## Research Questions

- **The Motivation Link:** Does high Career Goal Clarity correlate with stronger Study Consistency?
- **The Career Pivot:** How do psychological barriers differ between students pursuing technical (AI/Cybersecurity) vs management roles?
- **Holistic Modeling:** Can machine learning reveal how lifestyle, wellness, and motivation combine to create "Success Signatures"?
- **Feature Importance:** Which behavioral factors (sleep vs screen time) are most influential in distinguishing risk levels?

---

## Intended Use

| Use Case | Details |
|----------|---------|
| **Predictive Modeling** | Multi-class classification using XGBoost, CatBoost, or Neural Networks |
| **Behavioral Analytics** | Discovering hidden "why" factors — how Sleep Hygiene or Internal Barriers impact outcomes |
| **Explainable AI (XAI)** | Using SHAP or LIME to explain why a specific student is flagged as high-risk |

> **Note on methodology:** This is a hybrid dataset intended for methodological demonstration, educational projects, and research prototyping. It preserves realistic statistical relationships but is designed for practising data science techniques rather than making definitive clinical or psychological claims.

---

## Notebook Contents

### 1. Data Loading & Descriptive Statistics
- Downloads dataset via `kagglehub`
- Inspects shape, column names, data types, and summary statistics
- Displays all unique categorical values per column

### 2. Distribution Visualisation
- Histograms with mean/median lines and skewness annotations for numerical features
- Pie charts showing the distribution of all categorical features

### 3. Understanding the Problem
- Defines the target variable and risk level criteria
- Outlines the early warning system concept — viewing students as emerging professionals, not just test scores

### 4. Inferential Statistics
Each test includes a **when-to-use explanation**, **hypotheses**, and a **worked example on the dataset**.

| Test | Dataset Example |
|------|----------------|
| **Chi-Square (χ²)** | Is `gender` associated with `performance_risk_level`? |
| **Independent t-test** | Do Male vs Female students differ in `stress_level`? |
| **Paired t-test** | Did a simulated wellness intervention change `energy_level`? |
| **One-Way ANOVA** | Does `daily_productivity` vary across `year_class` (5 groups)? |
| **Z-test** | Are High Risk students significantly more stressed than the population mean? |
| **F-test (Levene / Bartlett)** | Do Male vs Female students have equal variance in `daily_productivity`? |
| **Wilcoxon Signed-Rank** | Non-parametric before/after test with Shapiro-Wilk normality pre-check |

### 5. Regression Analysis

| Model | Target | Notes |
|-------|--------|-------|
| **Linear Regression** | `daily_productivity` (continuous) | sklearn coefficients + statsmodels OLS p-values, actual vs predicted plot |
| **Logistic Regression (Binary)** | High Risk vs Not High Risk | Coefficients as odds ratios, confusion matrix heatmap |
| **Ordinal Regression** | `performance_risk_level` (Low < Moderate < High) | Proportional odds model — respects the natural ordering of risk levels |
| **Nominal (Multinomial) Logistic** | `performance_risk_level` (3 unordered classes) | Contrasts with ordinal to illustrate the cost of ignoring category order |

---

## Setup

**Install dependencies**

```bash
pip install kagglehub pandas numpy matplotlib scipy scikit-learn statsmodels seaborn
```

**Kaggle API token** (required to download the dataset)

1. Go to kaggle.com → Account → Create New Token → download `kaggle.json`
2. Place it at:
   - Linux/Mac: `~/.kaggle/kaggle.json`
   - Windows: `%USERPROFILE%\.kaggle\kaggle.json`

**Run**

Open `Student_Performance.ipynb` in Jupyter or VS Code and run all cells top to bottom.
