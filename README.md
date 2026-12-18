# MoumiBanerjee_LinearRegressionn
🚗 Used Car Resale Price Prediction — Linear Regression
📌 Overview
This project performs end-to-end data cleaning, exploratory data analysis (EDA), visualization, and linear regression modeling on a real-world used-car dataset (moumi_linear_regression.xlsx). The goal is to predict the resale price (in lakh) of a used car from attributes such as age, kilometers driven, engine capacity, mileage, fuel type, and showroom price.

📂 Dataset
File: moumi_linear_regression.xlsx (Sheet: Data)

Rows: ~2,000 records (1,985 after cleaning)

Columns:

Column	Description
car_id	Unique car identifier (dropped during cleaning)
car_age_years	Age of the car in years
km_driven	Total distance driven (km)
engine_cc	Engine capacity (cc)
mileage_kmpl	Fuel efficiency (km/l)
fuel_type	Petrol / Diesel / CNG
showroom_price_lakh	Original showroom price (lakh)
resale_price_lakh	Target — resale price (lakh)
🧹 Data Cleaning Performed
Dropped duplicate rows (15 duplicates removed).

Standardized fuel_type — fixed inconsistent casing (PETROL/petrol → Petrol), handled missing values as Unknown.

Corrected invalid car_age_years — negative values and ages > 30 years treated as missing.

Corrected impossible mileage_kmpl — values outside 5–35 km/l treated as missing.

Imputed missing numeric values using column medians.

Dropped car_id as a non-informative identifier.

📊 Visualizations
The notebook includes 4 EDA plots:

Line plot: Showroom Price vs Resale Price (sorted)

Scatter plot: Showroom Price vs Resale Price

Histogram: Distribution of Resale Price

Scatter by fuel type: Showroom vs Resale Price colored by Petrol / Diesel / CNG / Unknown

🤖 Model
Algorithm: Linear Regression (scikit-learn)

Train/Test Split: 80% / 20%

Evaluation Metrics:

Mean Squared Error (MSE)

R² Score

Mean Absolute Error (MAE)

Outputs: Comparison table (Actual vs Predicted) + final visualization of the regression fit.

🛠️ Tech Stack
Python 3

pandas, numpy — data manipulation

matplotlib, seaborn — visualization

scikit-learn — modeling & evaluation

Google Colab — development environment
