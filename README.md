# 🚗 Car Price Prediction -- Exploratory Data Analysis

A Python-based data analysis project exploring a used-car dataset to
understand the factors associated with car selling prices. This project
currently focuses on data inspection, feature engineering, categorical
encoding, and visual exploration.

## 📌 Project Overview

The objective is to explore a used-car dataset and prepare relevant
features for a future car-price prediction model.

The current notebook includes: - Loading and inspecting the dataset with
**Pandas** and **NumPy** - Reviewing dataset dimensions, data types,
summary statistics, and missing values - Selecting relevant columns for
analysis - Creating a vehicle-age feature (`No\_year`) - Applying one-hot
encoding to categorical variables - Exploring correlations and feature
relationships - Visualizing relationships with pair plots and a
correlation heatmap

> \*\*Project status:\*\* Exploratory Data Analysis (EDA) and preprocessing.
> A trained prediction model and model evaluation are not included in
> the current notebook yet.

## 📂 Repository Structure

``` text
Car-Price-Prediction/
│
├── Car\_Price\_Prediction\_.ipynb   # EDA and preprocessing notebook
├── car\_prediction\_data.csv       # Used-car dataset
├── README.md                     # Project documentation
├── requirements.txt              # Python dependencies



## 📊 Dataset Description

The CSV file contains **301 records and 9 columns**.

Column            Description

\---

`Car\_Name`        Name/model of the car
`Year`            Year of manufacture
`Selling\_Price`   Selling price of the car
`Present\_Price`   Present/ex-showroom price
`Kms\_Driven`      Distance driven in kilometres
`Fuel\_Type`       Fuel category
`Seller\_Type`     Type of seller
`Transmission`    Transmission category
`Owner`           Previous-owner indicator

`Selling\_Price` is the natural target column for a future supervised
learning model. The current notebook explores it but does not train a
model.

## 🛠️ Tools \& Technologies

* **Python** -- programming language
* **Pandas** -- data loading and manipulation
* **NumPy** -- numerical operations
* **Matplotlib** -- data visualization
* **Seaborn** -- statistical visualizations
* **Google Colab** -- analysis environment

## ⚙️ Steps Performed

### 1\. Data Loading and Inspection

Loaded the CSV dataset and examined sample records, dimensions, column
types, descriptive statistics, and missing-value counts.

### 2\. Feature Selection

Selected the following fields for the analysis:

`Year`, `Selling\_Price`, `Present\_Price`, `Kms\_Driven`, `Fuel\_Type`,
`Seller\_Type`, `Transmission`, and `Owner`.

### 3\. Feature Engineering

Created a `No\_year` feature by subtracting the manufacturing year from a
reference year:

``` python
final\_dataset\["No\_year"] = 2021 - final\_dataset\["Year"]
```

**Note:** The notebook currently uses 2021 as a fixed reference year.
Update this reference year before using the feature for a current
analysis or prediction workflow.

### 4\. Categorical Encoding

Applied one-hot encoding to categorical columns using:

``` python
final\_dataset = pd.get\_dummies(final\_dataset, drop\_first=True)
```

### 5\. Exploratory Data Analysis

Explored numerical correlations and feature relationships using a pair
plot and correlation heatmap.

## ▶️ How to Run the Project

1. Clone the repository:

``` bash
git clone https://github.com/YOUR-USERNAME/Car-Price-Prediction.git
```

2. Move into the project folder:

``` bash
cd Car-Price-Prediction
```

3. Install dependencies:

``` bash
pip install -r requirements.txt
```

4. Launch Jupyter Notebook:

``` bash
jupyter notebook
```

5. Open `Car\_Price\_Prediction\_.ipynb` and run the cells in order.

Make sure `car\_prediction\_data.csv` is in the same folder as the
notebook.

## 📦 Requirements

The project uses the following Python packages:

``` text
numpy
pandas
matplotlib
seaborn
Google colab
```

## 🔍 Future Improvements

* \[ ] Improve data validation and missing-value handling.
* \[ ] Review the fixed reference year used in the vehicle-age feature.
* \[ ] Add further exploratory visualizations and insights.
* \[ ] Split the data into training and testing sets.
* \[ ] Train regression models such as Linear Regression, Decision
Tree, and Random Forest.
* \[ ] Evaluate models using MAE, MSE, RMSE, and R².
* \[ ] Compare model performance and select an appropriate model.
* \[ ] Build an interactive car-price prediction application using
Streamlit.

## 👨‍💻 Author

**Praatik Kohadd**

GitHub: https://github.com/Pratikkohad1999

\---

⭐ If you find this project useful, consider giving the repository a
star!

