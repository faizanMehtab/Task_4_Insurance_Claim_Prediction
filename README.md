📊 Task 4: Insurance Charges Prediction using Linear Regression
📌 Objective

The objective of this task is to analyze the Insurance dataset and build a Linear Regression model to predict medical insurance charges based on personal attributes such as age, BMI, smoking status, and region.

## Dataset Description

The dataset (insurance.csv) contains 1338 records with the following features:

Column	Description
age	Age of the individual
sex	Gender (male / female)
bmi	Body Mass Index
children	Number of children
smoker	Smoking status (yes / no)
region	Residential region
charges	Medical insurance charges (target variable)
## Libraries Used

Pandas – Data handling and preprocessing

Matplotlib – Data visualization

Seaborn – Advanced visualizations

Scikit-learn – Model training and evaluation

📈 Exploratory Data Analysis (EDA)

The following visualizations were created to understand the data:

Scatter plot of Age vs Insurance Charges

Scatter plot of BMI vs Insurance Charges

Box plot of Smoking Status vs Insurance Charges

These plots show that age, BMI, and especially smoking status strongly influence insurance charges.

🔄 Data Preprocessing

Converted categorical variables (sex, smoker) into numerical values

Applied one-hot encoding to the region column

Split data into training (80%) and testing (20%) sets

## Model Used

Linear Regression

The model was trained using the training dataset and evaluated on the test dataset.

📉 Model Evaluation

The model performance was evaluated using:

Mean Absolute Error (MAE): ~4181

Root Mean Squared Error (RMSE): ~5796

These results indicate that the model provides reasonable predictions for a simple linear regression approach.

## Conclusion

Smoking status has the largest impact on insurance charges

Age and BMI also significantly affect costs

Linear Regression provides a good baseline model, though more advanced models could further improve accuracy