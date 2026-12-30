# Titanic Survival Classification

An end-to-end **machine learning classification project** predicting passenger survival on the RMS Titanic using exploratory data analysis, feature engineering, and supervised classification models.

---

## Overview

Based on the classic Titanic dataset, this project explores how passenger attributes—such as ticket class, sex, age, family size, fare, and embarkation port—correlate with survival. It walks through data cleaning, visual analysis, feature preprocessing, and model training/evaluation.

## Key Workflow

1. **Exploratory Data Analysis (EDA)** — Visualizing survival distributions across features using plots stored in `Images/`.
2. **Data Cleaning & Preprocessing** — Handling missing values (e.g., `Age`, `Embarked`, `Cabin`), encoding categorical variables, and scaling numerical features.
3. **Feature Engineering** — Extracting meaningful signals from passenger metadata.
4. **Model Training & Evaluation** — Training classification algorithms and comparing accuracy/performance.

## Project Structure

```text
titanic-survival-classification/
├── Data/               # Raw and/or processed Titanic dataset files
├── Images/             # EDA plots and model visualizations
├── Requirement.txt     # Python package dependencies
└── titanic.ipynb       # Main Jupyter notebook with EDA, preprocessing, and modeling
```

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/Sage4017/titanic-survival-classification.git
   cd titanic-survival-classification
   ```

2. **Install dependencies**
   ```bash
   pip install -r Requirement.txt
   ```
   *(If `Requirement.txt` is empty, install standard ML packages: `pip install pandas numpy matplotlib seaborn scikit-learn jupyter`)*

3. **Run the notebook**
   ```bash
   jupyter notebook titanic.ipynb
   ```
