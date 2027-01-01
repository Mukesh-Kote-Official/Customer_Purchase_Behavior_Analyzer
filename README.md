<div align="center">

# 🛒 Customer Purchase Behavior Analyzer
### Data Preprocessing & Feature Engineering

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-purple)
![NumPy](https://img.shields.io/badge/NumPy-Scientific_Computing-blue)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)

**CSV + JSON + SQL → ek clean, merged dataset (1,100 × 96)**

[Overview](#-overview) • [Data](#-dataset) • [Pipeline](#-pipeline) • [Results](#-key-results) • [Visuals](#-visualizations) • [Run](#%EF%B8%8F-how-to-run)

</div>

---

## 🎯 Overview

Ye project customers ke purchase behavior ko analyze karta hai aur teen alag format ke data se Machine Learning ke liye dataset taiyar karta hai. Abhi koi model train nahi kiya gaya hai.

## 🗺️ Project Architecture

<div align="center">

[![Architecture diagram](https://gitdiagram.com/mukesh-kote-official/customer_purchase_behavior_analyzer/diagram.png)](https://gitdiagram.com/mukesh-kote-official/customer_purchase_behavior_analyzer)

</div>

## 📊 Dataset

Data educational practice ke liye hai.

| File | Content | Rows × Columns |
|---|---|---|
| `users_data.csv` | Customer details | 300 × 6 |
| `sales_data.json` | Transactions | 1,100 × 6 |
| `inventory.sql` | Product catalog | 50 × 5 |

**Missing values**

| Column | Missing | Fill method |
|---|---:|---|
| `age` | 15 | Mean |
| `gender` | 15 | Most frequent |
| `city` | 15 | Most frequent |
| `amount` | 30 | Mean |
| `payment_type` | 30 | Most frequent |

## 🔄 Pipeline

```mermaid
flowchart LR
    A[CSV, JSON, SQL] --> B[Data<br/>understanding]
    B --> C[Cleaning and<br/>imputation]
    C --> D[Outlier<br/>handling]
    D --> E[Date features<br/>and merge]
    E --> F[Encoding, binning<br/>and transforms]
    F --> G[Feature<br/>construction]
    G --> H[Scaling]
    H --> I[Final CSV<br/>1100 × 96]
```

### 1. Cleaning
- Duplicate, date aur negative value checks
- `SimpleImputer` (mean aur most frequent)
- KNN Imputer ka demo
- Registration se pehle wali 189 sales par `before_registration` flag

### 2. Outlier handling

| Method | Outliers in `amount` |
|---|---:|
| Z-score | 18 |
| IQR | 66 |

**IQR + Winsorization** use kiya, isliye koi row remove nahi hui.

### 3. Encoding and binning

| Technique | Applied to |
|---|---|
| Label encoding | `payment_mode` (Cash / Digital) |
| One-hot encoding | `gender`, `city`, `category`, `payment_type` |
| Ordinal encoding | `spending_group`, `age_group` |
| Quantile binning | Total spend → Low, Medium, High |
| Custom binning | `age` → Young, Adult, Senior |

### 4. Feature construction

| Feature | Meaning |
|---|---|
| `total_spend` | Customer ka total kharcha |
| `purchase_frequency` | Kitni baar kharida |
| `avg_monthly_spend` | Active months ka average kharcha |
| `days_since_last_purchase` | Aakhri kharidari ke baad ke din |
| `spend_<category>` | Category-wise kharcha |

### 5. Transformation and scaling

| `amount` version | Skew |
|---|---:|
| Original | 2.68 |
| Square root | 1.07 |
| Log | **0.08** |

`StandardScaler` aur `MinMaxScaler` dono apply karke summary statistics compare ki hain.

## 🔍 Key Results

| Measure | Before | After |
|---|---:|---:|
| Missing values | 105 | 0 |
| Amount outliers (IQR) | 66 | 0 |
| Sales records | 1,100 | 1,100 |

| Category | Total spend |
|---|---:|
| Home | 15,208.91 |
| Books | 13,496.88 |
| Clothing | 10,484.39 |
| Beauty | 8,833.24 |
| Grocery | 8,757.40 |
| Toys | 6,886.01 |
| Electronics | 6,029.92 |
| Sports | 5,147.66 |

## 📈 Visualizations

### Missing values
![Missing Values](images/01_missing_values.png)

### Outliers before and after
![Outliers](images/02_outliers_boxplot.png)

### Feature transformation
![Transformations](images/03_skewness_histograms.png)

### Category-wise spend
![Category Spend](images/04_category_spend.png)

## 📁 Project Structure
 
```text
Customer_Purchase_Behavior_Analyzer/
│
├── Customer_Purchase_Behavior_Analyzer.ipynb  
├── README.md                                  
│                   
├── data/                                      
│   ├── users_data.csv
│   ├── sales_data.json
│   ├── inventory.sql
│   └── Clean_data
│            ├── final_cleaned_dataset
│ 
├── summary_report.pdf                      
├── eda_report.html                         
│
└── images/                                     
    ├── 01_missing_values.png
    ├── 02_outliers_boxplot.png
    ├── 03_skewness_histograms.png
    └── 04_category_spend.png
```

## ⚙️ How to Run

```bash
pip install numpy pandas matplotlib scipy scikit-learn jupyter fg-data-profiling
jupyter notebook Customer_Purchase_Behavior_Analyzer.ipynb
```

Run karne se pehle notebook ke loading cells me file paths apne folder ke hisaab se badlein, phir **Run All** karein.

## ⚠️ Limitations

- Sales `amount` aur product `price` aapas me match nahi karte.
- Imputation aur scaling poore data par fit hue hain. Modelling me pehle train/test split karein, warna **data leakage** hoga.

## 👨‍💻 Author

**Mukesh kote**
