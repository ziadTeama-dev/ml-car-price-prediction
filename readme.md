# Used Car Price Prediction 🚗💰

This project focuses on predicting the prices of used cars using machine learning techniques.  
It demonstrates the full pipeline from data cleaning and exploration to modeling, evaluation, and visualization.

---

## 📌 Project Overview
- **Goal**: Build a regression model to predict car prices based on features such as mileage, year, fuel type, etc.  
- **Tech stack**: Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook.

---

## 🔎 Steps
1. **Data Cleaning & Preprocessing**  
   - Handled missing values.  
   - Processed categorical variables.  

2. **Exploratory Data Analysis (EDA)**  
   - Visualized distributions and correlations
   ([heatmaps](images/heatmap_priceVsAll.png)
   [histogram](images/price_hist.png),etc_in_images).  
   - Identified important features affecting car price.  

3. **Modeling**  
   - Applied **XGBRegressor** for price prediction.
   - Applied **LinearRegrsion** but didn't get good result at all  

4. **Evaluation**  
   - Achieved **R² score ~ 0.83** (model explains 83% of price variance).  
   - Visualized actual vs. predicted values.  
   - Added error-based visualization to highlight outliers.  

---

## 📊 Results
- The model performs well, capturing most of the variance in car prices.  
- Outliers with very high or unusual prices were harder to predict.  

Example visualization:  

![Prediction Scatter](images/prediction_scatter.png)  
![heatmap](images/heatmap_priceVsAll.png)  
![Price_histo](images/price_hist.png)

-[other_vis](Used_car.ipynb)  



---
## 🔨 requirement
-['proj_requirement'](requirement.txt)
-for installation **(pip install -r requirements.txt)**

## 🚀 Next Steps
- Perform **feature engineering** (e.g., group rare colors into "Other").    
- Apply hyperparameter tuning.  
- Collect more features (e.g., accident history, car condition).
- Try to better visualization using **Power-Bi**  

---

## 📂 Project Structure
📦 used-car-price-prediction
┣ 📜 Used_car.ipynb # Main notebook with full pipeline
┣ 📜 README.md # Project description
┣ 📜 requirement.txt # library needed
┣ 📂 images/ # Visualization screenshots


* Note *
- you won't find the Data folder in project files because it's too large so insteed that is link to the dataset
- url -> "https://www.kaggle.com/datasets/austinreese/craigslist-carstrucks-data"
- after downloading it and extract data put it into folder named **Data**
- then you can run the code if want
 **thanks**
