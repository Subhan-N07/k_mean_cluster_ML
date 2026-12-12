# k_mean_cluster_ML

INSURANCE
# Medical Insurance Cost Analysis (EDA)

Exploratory Data Analysis (EDA) on the Medical Cost Personal Dataset (`insurance.csv`) using Python, Pandas, Matplotlib, and Seaborn to uncover demographic and lifestyle factors driving healthcare insurance charges.

## 📊 Dataset Overview

The dataset contains **1,338 records** across **7 features** with **zero missing values**[cite: 4]:

| Feature | Data Type | Description | Summary / Categories |
| :--- | :--- | :--- | :--- |
| **`age`** | `int64` | Age of primary beneficiary | Range: `18` – `64` (Mean: `39.21`) |
| **`sex`** | `object` | Beneficiary gender | `male`, `female` |
| **`bmi`** | `float64` | Body Mass Index ($\text{kg/m}^2$) | Range: `15.96` – `53.13` (Mean: `30.66`) |
| **`children`** | `int64` | Number of dependents covered | Range: `0` – `5` (Mean: `1.09`) |
| **`smoker`** | `object` | Smoking status | `yes`, `no` |
| **`region`** | `object` | Residential area in the US | `southwest`, `southeast`, `northwest`, `northeast` |
| **`charges`** | `float64` | Individual medical costs billed | Range: `$1,121.87` – `$63,770.43` (Mean: `$13,270.42`)[cite: 4] |

## 🔍 Exploratory Data Analysis Workflow

1. **Data Inspection & Validation**
   * Checked dataset dimensions (`df.shape`), data types (`df.info()`), summary statistics (`df.describe()`), and verified data completeness (`df.isnull().sum()`).
2. **Numerical Feature Distributions**
   * Generated histograms with Kernel Density Estimates (`sns.histplot(..., kde=True, bins=20)`) for `age`, `bmi`, `children`, and `charges` to examine skewness and spread.
3. **Categorical Feature Distributions**
   * Created count plots (`sns.countplot()`) across `children`, `sex`, `smoker`, and `region` to inspect class balances and sample frequencies[cite: 4].

## 📈 Key Findings

* **Charges Distribution:** Medical `charges` are heavily right-skewed—while 75% of beneficiaries incur costs below **$16,639.91**, extreme outliers reach up to **$63,770.43**.
* **BMI Distribution:** `bmi` follows a roughly normal distribution centered around **30.66**, indicating a substantial portion of the dataset falls into the overweight/obese range.
* **Demographics & Lifestyle:** Gender (`sex`) and geographic `region` are fairly evenly distributed across the sample, whereas non-smokers significantly outnumber smokers, and beneficiaries with `0` dependents make up the largest family-size group[cite: 4].

## 🛠️ Tech Stack

* **Language:** Python 3
* **Data Manipulation:** NumPy, Pandas
* **Data Visualization:** Matplotlib, Seaborn
* **Environment:** Jupyter Notebook[cite: 4]
