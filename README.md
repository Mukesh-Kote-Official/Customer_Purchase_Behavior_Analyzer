# Customer Purchase Behavior Analyzer

Python me Data Preprocessing aur Feature Engineering pipeline (CSV, JSON, SQL).

## Files
- `Customer_Purchase_Behavior_Analyzer.ipynb`: code, output aur interpretation
- `users_data.csv`, `sales_data.json`, `inventory.sql`: input data
- `final_cleaned_dataset.csv`: notebook run karne par banti hai
- `summary_report.pdf`: 1 page theory aur observations
- `images/`: notebook ke graphs

## Kaise chalayein
```bash
pip install pandas numpy scipy scikit-learn matplotlib jupyter fg-data-profiling
jupyter notebook Customer_Purchase_Behavior_Analyzer.ipynb
```
Notebook me file path apne folder ke hisaab se badlein, phir **Run All** karein.

## Steps
Data Loading, Cleaning, Outlier Handling, Transformation, Feature Construction, Scaling, Final Report, EDA.

## Results
- Missing values: 105 se 0
- Amount outliers: 66 se 0
- Skewness: 2.68 se 0.08 (log)

## Graphs
### Missing Values
![01_missing_values](images/01_missing_values.png)

### Outliers Boxplot
![02_outliers_boxplot](images/02_outliers_boxplot.png)

### Skewness Histograms
![03_skewness_histograms](images/03_skewness_histograms.png)

### Category Spend
![04_category_spend](images/04_category_spend.png)

