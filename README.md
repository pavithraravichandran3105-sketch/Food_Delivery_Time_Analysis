# 🍔 Food Delivery Operations & Delay Analysis (EDA)

## 📌 Project Overview

Late deliveries can negatively impact customer satisfaction, customer retention, and operational efficiency in the food delivery industry.

This project analyzes **45,593+ food delivery records** across Indian cities to identify the key factors affecting delivery time and understand operational delays.

The analysis focuses on traffic density, weather conditions, multiple deliveries, festival demand, and delivery distance to uncover business insights and suggest improvements.

**Project Goal:** Identify the major factors contributing to delivery delays and provide data-driven recommendations to improve delivery performance.

## 🛠️ Tools & Technologies

- **Python** – Data analysis and feature engineering
- **Pandas** – Data manipulation and cleaning
- **NumPy** – Numerical calculations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Jupyter Notebook** – Development environment

## 🧹 Data Cleaning & Preprocessing

The following preprocessing steps were performed:

1. Handled missing values and inconsistent entries.
2. Replaced string-formatted `'NaN '` values with actual null values.
3. Converted delivery time, age, and ratings into appropriate numerical data types.
4. Used median imputation for numerical columns.
5. Used mode imputation for categorical columns.
6. Calculated restaurant-to-customer distance using the **Haversine Formula**.
7. Identified unrealistic GPS-based distance values.
8. Filtered distances above 50 km for the distance analysis.

## 📊 Exploratory Data Analysis (EDA)

The following analyses were performed:

- Traffic Density vs Delivery Time
- Weather Conditions vs Delivery Time
- Multiple Deliveries vs Delivery Time
- Distance vs Delivery Time
- Festival and Order Demand Analysis
- Delivery Performance Analysis

## 💡 Key Business Insights

1. **Traffic Impact:** Delivery time increases with traffic congestion. Average delivery time rises from approximately 21 minutes in low traffic to over 31 minutes during traffic jams.

2. **Festival Impact:** Festival periods show increased delivery durations, potentially due to higher order volumes and restaurant preparation delays.

3. **Multiple Deliveries:** Assigning multiple orders to a rider can increase delivery duration due to additional stops and travel requirements.

4. **Weather Impact:** Foggy and cloudy weather conditions are associated with longer delivery times.

5. **Distance Impact:** Delivery time generally increases as the distance between restaurants and customers increases.

6. **Data Quality:** Identified unrealistic GPS-based distance values and handled extreme observations to improve analysis reliability.

## 💼 Business Recommendations

- Optimize rider allocation based on real-time traffic conditions.
- Increase restaurant preparation-time estimates during festival periods.
- Limit multiple-order assignments during peak traffic hours.
- Prioritize nearby orders during high-demand periods.
- Use distance-based delivery time estimation.
- Improve GPS data validation to maintain accurate distance calculations.

## 🎯 Project Outcome

This project demonstrates how Python-based Exploratory Data Analysis can help identify operational bottlenecks, understand delivery delays, and support data-driven business decisions.

**Key Learning:** Data cleaning, feature engineering, statistical analysis, data visualization, and business insight generation.


## 🚀 How to Run This Project

### 1. Clone the Repository

```bash
git clone https://github.com/pavithraravichandran3105-sketch/Food_Delivery_Time_Analysis.git
cd Food_Delivery_Time_Analysis
```

### 2. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn
```

### 3. Download the Dataset

Download the dataset from [Kaggle – Food Delivery Dataset](https://www.kaggle.com/datasets/gauravmalik26/food-delivery-dataset).

Place `train.csv` inside the project directory.

### 4. Run the Project

Open `eda_project.ipynb` using Jupyter Notebook or VS Code.

Run all cells to perform data cleaning, exploratory data analysis, visualization, and business insight generation.

---




