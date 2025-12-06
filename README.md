---
# **Used Car Price Prediction for Great Motors (Nigeria)**

This project builds a machine learning model to predict the selling price of used cars on **Great Motors' digital marketplace**. Mechanics submit detailed assessments of each car, and this data is used to train a predictive model that helps the company list vehicles at fair and profitable prices.

Great Motors operates across Nigeria and relies on accurate valuation models to ensure transparency, customer trust, and profitability. This project supports that goal with a data-driven pricing system.

---

## **Project Objectives**

* Predict the **selling price** of a car (Amount in Million Naira)
* Use inspection attributes to build a robust pricing model
* Improve pricing accuracy and automate valuation
* Support Great Motors’ business decisions with machine learning insights

---

## **Dataset Features**

The dataset includes the following inspection fields:

* **Location**
* **Maker**
* **Model**
* **Year**
* **Colour**
* **Type**
* **Distance (Mileage)**
* **Amount (Target Variable – Million Naira)**

---

# **Notebook Workflow (From the Notebook Sections)**

Below is the **exact structure** of the notebook, fully expanded and explained:

---

## **1. Import Libraries**

This section loads all essential Python libraries for data handling, visualization, preprocessing, and model development, such as:

* Pandas
* NumPy
* Matplotlib / Seaborn
* Scikit-learn
* Others used in the notebook

---

## **2. Data Collection**

* Load the dataset into a pandas DataFrame
* Inspect the dataset shape and structure
* Preview the first rows
* Check for missing values and basic data types

---

## **3. Data Processing**

* Convert incorrect data types
* Standardize column names
* Extract relevant fields
* Format numerical and categorical values properly

This stage prepares raw data for cleaning.

---

## **4. Restructuring of Dataset**

* Reorganize columns for better readability
* Align fields that may be misplaced or inconsistent
* Combine or split fields if necessary
* Ensure the dataset follows a clean logical order

---

## **5. Cleaning of Dataset**

* Remove duplicates
* Fix inconsistent entries (e.g., wrong spellings in Maker, Type, Colour)
* Handle irregular formatting
* Remove unusable or corrupted rows

---

## **6. Finding Outliers**

Using visualization and statistical methods:

* Boxplots
* Z-score or IQR methods
* Mileage vs Year outlier checks
* Price outlier detection

This step ensures the model is not influenced by extreme, unrealistic values.

---

## **7. Removing Null Values**

* Identify missing values
* Apply appropriate strategies:

  * Drop rows
  * Impute values (mean, median, mode)
  * Replace with domain-specific defaults
* Ensure dataset completeness before encoding

---

## **8. Encoding**

Convert categorical fields into numerical formats for modeling:

* Label encoding (e.g., Maker, Model, Colour)
* One-hot encoding (where appropriate)
* Ensure consistency across training and testing sets

---

# **Technologies Used**

* Python
* Pandas, NumPy
* Scikit-learn
* Matplotlib, Seaborn
* Machine Learning Models (RandomForest, XGBoost, etc.)

---

# **How to Run the Project**

### **Clone the repo**

```bash
git clone https://github.com/yourusername/great-motors-car-price-prediction.git
cd great-motors-car-price-prediction
```

### **Install dependencies**

```bash
pip install -r requirements.txt
```

### **Open Notebook**

```bash
jupyter notebook
```

Select:
**car (zindi) 1.ipynb**

---

# **Expected Output**

* A trained model that predicts car prices
* Insights into feature importance
* Cleaned and structured dataset
* Visualizations highlighting patterns, outliers, and correlations


