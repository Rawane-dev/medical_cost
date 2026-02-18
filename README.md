# Medical Insurance Price Prediction

## 1. Project Overview
This project focuses on the end-to-end pipeline of preparing a medical insurance dataset for Machine Learning. Using patient data such as age, BMI, and smoking habits, we aim to predict the resulting medical insurance charges.

## 2. Exploratory Data Analysis (EDA)
I used **ydata-profiling** to perform an initial audit of the raw data. This automated process helped identify the following key areas for cleaning:
- **Missing Values:** 0 missing cells found.
- **Duplicates:** 1,435 duplicate rows identified.
- **Data Types:** Categorical strings (Sex, Smoker, Region) required conversion to numeric formats.

## 3. Data Cleaning & Preprocessing
To ensure the model receives high-quality data, the following steps were performed:

* **Handling Missing Values:** Confirmed 0 missing values; no imputation was needed.
* **Removing Duplicates:** Dropped 1,435 duplicate rows to prevent the model from over-learning specific entries.
* **Standardizing Formats:** * Mapped `sex` and `smoker` to binary values (0 and 1).
    * Converted `region` into numerical categories (1-4).
* **Feature Scaling:** * **Method:** `StandardScaler`
    * **Why:** I applied this to `age`, `bmi`, and `children`. This centers the features around a mean of 0 and scales them to a standard deviation of 1. This prevents variables with larger numbers (like age) from having an unfair influence over variables with smaller numbers (like number of children).



## 4. Training the Model
After testing both Linear Regression and Random Forest, I chose the **Random Forest Regressor** for the final implementation. 
- **Why Random Forest?** It captures complex, non-linear relationships in the data (like the high impact of smoking combined with BMI) much better than a simple linear model.
- **Data Split:** 80% Training / 20% Testing.



## 5. Results & Evaluation
The Random Forest model outperformed the linear baseline:
- **R2 Score:** ~0.87 (The model explains 88% of the price variance).
- **Mean Absolute Error (MAE):** ~$2,662 (The average prediction is off by roughly $2,600).

## 6. How to Run
1. Install requirements: `pip install pandas ydata-profiling scikit-learn`
2. Run the Jupyter Notebook `script.ipynb`.
3. View the `data_report.html` for the full profiling analysis.

## 7. Conclusions
The cleaning process significantly improved the reliability of the model. Random Forest proved to be a robust choice for this dataset, effectively handling the complexities of insurance risk factors.
