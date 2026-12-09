# 🚗 Car Price Prediction – Exploratory Data Analysis (EDA)

### 📊 A Data Analysis Project Using Python

**Author:** Pratik Kohad

---

## 🎯 1. Project Overview

The objective of this project is to perform Exploratory Data Analysis (EDA) on a used-car dataset to understand the factors and patterns associated with car selling prices.

The analysis explores relationships between selling price and different car attributes, including manufacturing year, present price, kilometres driven, fuel type, seller type, transmission and previous ownership.

This project focuses on data understanding, data cleaning, statistical analysis and visualization.

## 💼 2. Business Problem

Understanding used-car prices is important for both buyers and sellers.

The purpose of this analysis is to explore:

- How does present price relate to selling price?
- How does the number of kilometres driven relate to selling price?
- Does fuel type affect the distribution of selling prices?
- How do transmission types differ in selling price?
- How does manufacturing year relate to selling price?
- What patterns can be identified through exploratory data analysis?

## 📂 3. Dataset Information

**Dataset:** `car_prediction_data.csv`

| Property | Details |
|---|---|
| Original records | 301 |
| Total columns | 9 |
| Records after duplicate removal | 299 |
| Missing values | 0 |
| Duplicate records detected | 2 |
| Unique car names | 98 |

### Dataset Attributes

| Column | Description |
|---|---|
| Car_Name | Name of the car |
| Year | Manufacturing year |
| Selling_Price | Selling price |
| Present_Price | Present price |
| Kms_Driven | Kilometres driven |
| Fuel_Type | Fuel category |
| Seller_Type | Dealer or Individual |
| Transmission | Manual or Automatic |
| Owner | Previous ownership information |

## 🛠️ 4. Technologies Used

- 🐍 Python
- 🐼 Pandas – Data manipulation and analysis
- 🔢 NumPy – Numerical operations
- 📊 Matplotlib – Data visualization
- 🎨 Seaborn – Statistical visualization

## 🔍 5. Project Workflow

### Step 1: Data Loading and Understanding
- Imported the required Python libraries.
- Loaded the CSV dataset using Pandas.
- Examined the first eight records.
- Checked dataset shape, rows, columns and data types.
- Used `info()` and `describe()` for understanding the dataset.

### Step 2: Data Cleaning
- Checked missing values using `isnull().sum()`.
- Calculated missing-value percentages.
- Identified duplicate records.
- Displayed duplicate rows.
- Removed duplicate records using `drop_duplicates()`.

### Step 3: Categorical Data Analysis
Used `value_counts()` to understand the distribution of:
- Fuel Type
- Seller Type
- Transmission
- Previous Owners

### Step 4: Data Visualization

Created different visualizations to understand the dataset.

| Visualization | Analysis |
|---|---|
| Countplot | Fuel type distribution |
| Countplot | Seller type distribution |
| Countplot | Manual vs Automatic cars |
| Countplot | Previous owner distribution |
| Barplot | Average selling price by fuel type |
| Barplot | Average selling price by transmission |
| Histogram | Selling price distribution |
| Histogram | Present price distribution |
| Histogram | Kilometres driven distribution |
| Boxplot | Selling price outlier analysis |
| Boxplot | Selling price by fuel type |
| Boxplot | Selling price by transmission |
| Boxplot | Selling price by seller type |
| Scatterplot | Selling price vs present price |
| Scatterplot | Selling price vs kilometres driven |
| Scatterplot | Selling price vs manufacturing year |
| Line chart | Average selling price by manufacturing year |
| Correlation heatmap | Relationships between numerical variables |

## 📈 6. Key Analysis Areas

### Univariate Analysis
Understanding individual variables through frequency distributions, value counts, countplots and histograms.

### Bivariate Analysis
Exploring relationships between two variables using barplots, scatterplots and boxplots.

### Multivariate Analysis
Using a numerical correlation matrix and heatmap to examine relationships among numerical variables.

### Trend Analysis
Grouping selling prices by manufacturing year to observe year-wise average selling-price patterns.

## 💡 7. Key Observations

Based on the original dataset:

- The dataset contains 301 records and 9 columns.
- No missing values were identified.
- Two duplicate records were detected and removed.
- Petrol is the most frequent fuel category, with 239 records.
- Dealer is the most frequent seller category, with 195 records.
- Manual transmission is the most frequent transmission category, with 261 records.
- Present price and selling price show a strong positive correlation in the dataset.

*These observations are descriptive and should not be interpreted as proof of causation.*

## ▶️ 8. How to Run This Project

**Step 1:** Clone the repository.

```bash
git clone https://github.com/Pratikkohad1999/Car-Price-Prediction.git
```

**Step 2:** Open the project folder.

```bash
cd Car-Price-Prediction
```

**Step 3:** Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**Step 4:** Start Jupyter Notebook.

```bash
jupyter notebook
```

**Step 5:** Open the notebook:

`Car_Price_Prediction_final_(1).ipynb`

Run the notebook cells sequentially.

**Important:** Keep `car_prediction_data.csv` in the same folder as the notebook.

## 📁 9. Repository Structure

```text
Car-Price-Prediction-EDA/
│
├── Car_Price_Prediction_final_(1).ipynb
│
├── car_prediction_data.csv
│
└── README.md
```

## 👨‍💻 10. Author

**Pratik Kohad**

MSc Data Science

Interested in Data Analytics, Python, SQL, Data Visualization and Exploratory Data Analysis.

⭐ If you find this project useful, feel free to star the repository!

---

**Project Focus:** Data Cleaning | Exploratory Data Analysis | Statistical Analysis | Data Visualization
## 👨‍💻 Author

**Praatik Kohadd**

GitHub: https://github.com/Pratikkohad1999

\---

⭐ If you find this project useful, consider giving the repository a
star!

