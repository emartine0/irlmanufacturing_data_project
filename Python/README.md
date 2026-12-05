## 📊 Python
- **Exploratory Data Analysis of M1 & M2**
- **Hypothesis Testing for conjectures derived from EDA**
- **Conclusions**
---

### HP Structure
```
    Normality Test (e.g. Shapiro-Wilk)
    |
    ├── P>0.05
    |   │
    |   └── Homocedasticity Test (e.g. Levene)
    |       |
    |       ├── P>0.05
    |       |   │
    |       |   └── One-way ANOVA (e.g. Fisher)
    |       |       |
    |       |       └── Post Hoc (e.g. Tukey)
    |       |
    |       └── P<=0.05
    |           │
    |           └── One-way ANOVA (e.g. Welch)
    |               |
    |               └── Post Hoc (e.g. Games-Howell)
    |
    └── P<=0.05
        │
        ├── Data Tranformation (e.g. log(), sqrt())
        |   |
        |   └── Normality Test
        |
        └── Non Parametric Test (e.g. H Test Kruskal-Wallis)
```

## 📂 Structure
```
├── Python/
   ├── requirements.txt                     # Required libraries to install
   ├── EDA_manufacturing_m1.ipynb           # Python machine1 EDA
   ├── EDA_manufacturing_m2.ipynb
   ├── HP_manufacturing_m1.ipynb            # Python machine1 hypothesis testing
   ├── HP_manufacturing_m2.ipynb
   └── README.md
```
