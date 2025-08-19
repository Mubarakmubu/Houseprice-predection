# House Price Prediction Project
* Summary
-  This project implements a machine learning solution to predict house prices using various property features. The workflow includes data preprocessing, exploratory data analysis, model training with multiple algorithms, and evaluation. The best performing model achieved an RMSE of 0.46 and R² score of 0.51, indicating moderate predictive performance

#  Project Structure
<img width="385" height="316" alt="image" src="https://github.com/user-attachments/assets/9372572b-8fad-4df1-b0ba-10af4bfd8e63" />

# Dependencies
- <img width="634" height="255" alt="image" src="https://github.com/user-attachments/assets/83a2cd46-d33e-4990-b75f-9d388c533bf9" />

#  Dataset

- date: Date of sale

- price: Sale price (target variable)

- bedrooms: Number of bedrooms

- bathrooms: Number of bathrooms

- sqft_living: Square footage of living space

- sqft_lot: Square footage of lot

- floors: Number of floors

- waterfront: Waterfront property indicator

- view: View quality rating

- condition: Property condition rating

- sqft_above: Square footage above ground

- sqft_basement: Square footage of basement

- yr_built: Year built

- yr_renovated: Year renovated

- street: Street address

- city: City

- statezip: State and ZIP code

- country: Country

# Workflow

1  Data Loading & Exploration: Loaded the dataset and examined its structure

2 Data Preprocessing:

  - Removed non-predictive columns (date, street, city, statezip, country)

  - Encoded categorical variables using one-hot encoding

   - Scaled numerical features using StandardScaler

   -3 Exploratory Data Analysis: Visualized price distribution
  
  4  Model Training: Split data and trained three models:

 -   Linear Regression
 
   -  Random Forest

-  XGBoost

5  Model Evaluation: Compared models using RMSE and R² scores

6  Feature Importance: Analyzed which features most influenced predictions

7  Hyperparameter Tuning: Optimized Random Forest parameters using GridSearchCV

* Results

<img width="442" height="210" alt="image" src="https://github.com/user-attachments/assets/fe9090e7-85c7-43a0-ae61-a60078c2b8fa" />

#  Model Performance Analysis
 
* Accuracy (RMSE)

 - Linear Regression: 0.465 (Best performer)

  - Random Forest: 0.535

   - XGBoost: 0.839 (Poorest performer)

 #Feature Importance

- The Random Forest feature importance analysis revealed that the most influential predictors of house price were:

1  Square footage of living space (sqft_living)

 2  Square footage above ground (sqft_above)

3  Number of bathrooms (bathrooms)

4  Number of bedrooms (bedrooms)

5  Square footage of lot (sqft_lot)

#  How to Run

1  Install the required dependencies

2  Download the dataset and update the file path in the notebook

 3  Run the Jupyter notebook cells sequentially

 #  Future Improvements

- Collect more data or additional relevant features

- Experiment with different feature engineering techniques

- Try additional algorithms like Gradient Boosting or Neural Networks

- Perform more extensive hyperparameter tuning

  











