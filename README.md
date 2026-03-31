![Titanic EDA Banner](images/banner.png)
# 🚢 Titanic Dataset - Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3.9+-blue?style=flat&logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=flat&logo=jupyter)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green?style=flat&logo=pandas)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-teal?style=flat)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat)

## 📌 Project Overview

An end-to-end Exploratory Data Analysis (EDA) of the famous Titanic dataset. This project uncovers key patterns and factors that influenced passenger survival using Python data analysis and visualization libraries.

**Key Question:** *What factors determined whether a passenger survived the Titanic disaster?*

---

## 📊 Key Findings

| Factor | Insight |
|--------|---------|
| 🚺 **Gender** | Women had a **74.2%** survival rate vs men at **18.9%** |
| 🎫 **Class** | 1st class passengers were **2.5x** more likely to survive than 3rd class |
| 💰 **Fare** | Higher fare (proxy for wealth) strongly correlated with survival |
| 👶 **Age** | Children had a slightly higher survival rate |

---

## 📁 Project Structure

```
titanic-eda/
│
├── titanic_eda.ipynb        # Main Jupyter Notebook (full analysis)
├── requirements.txt         # Python dependencies
├── README.md                # This file
│
└── images/                  # Auto-generated charts
    ├── survival_overview.png
    ├── gender_survival.png
    ├── class_survival.png
    ├── age_analysis.png
    ├── fare_analysis.png
    └── correlation_heatmap.png
```

---

## 🛠️ Tech Stack

- **Python 3.9+**
- **Pandas** — Data manipulation and analysis
- **NumPy** — Numerical operations
- **Matplotlib** — Base plotting
- **Seaborn** — Statistical visualizations

---

## 🚀 How to Run

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/titanic-eda.git
cd titanic-eda
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter Notebook
```bash
jupyter notebook titanic_eda.ipynb
```

> **Note:** The dataset is loaded directly from a URL — no manual download needed!

---

## 📈 Visualizations

The notebook generates 6 key charts:

1. **Survival Overview** — Count and percentage of survivors
2. **Gender vs Survival** — "Women and children first" in numbers
3. **Class vs Survival** — How ticket class affected survival odds
4. **Age Distribution** — Age patterns among survivors vs non-survivors
5. **Fare Analysis** — Relationship between fare and survival
6. **Correlation Heatmap** — Feature relationships at a glance

---

## 💡 Conclusions

1. **Gender was the strongest predictor** — being female dramatically increased survival chances
2. **Wealth/Class mattered** — 1st class passengers had life-boat priority
3. **Age had moderate impact** — younger passengers had slightly better odds
4. **Family size** had mixed effects — very large families had lower survival rates

---

## 📚 Dataset

- **Source:** [Kaggle Titanic Competition](https://www.kaggle.com/c/titanic)
- **Rows:** 891 passengers
- **Features:** 12 columns (PassengerId, Survived, Pclass, Name, Sex, Age, SibSp, Parch, Ticket, Fare, Cabin, Embarked)

---

## 🔗 Connect

- **GitHub:** [Your GitHub](https://github.com/YOUR_USERNAME)
- **LinkedIn:** [Your LinkedIn](https://linkedin.com/in/YOUR_PROFILE)

---

*⭐ If you found this helpful, please give it a star!*
