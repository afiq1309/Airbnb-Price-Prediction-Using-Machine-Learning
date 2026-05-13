# 🏠 Airbnb Price Prediction Using Machine Learning

A machine learning project focused on predicting Airbnb listing prices using listing attributes, review metrics, and property information. This project compares multiple regression models including Linear Regression, Artificial Neural Network (ANN), and Deep Neural Network (DNN) to identify the best-performing approach for Airbnb price prediction.

### 📌 Project Overview
Accurately predicting Airbnb listing prices helps hosts remain competitive while assisting guests in identifying fair-value accommodations. This project analyzes Airbnb listing data and develops predictive machine learning models capable of estimating listing prices based on various numerical and categorical features.

The project compares:
- Linear Regression
- Artificial Neural Network (ANN)
- Deep Neural Network (DNN)

to evaluate how well traditional and deep learning approaches model Airbnb pricing behavior.

### 🚀 Features
- Airbnb price prediction using machine learning
- Data preprocessing and feature engineering pipeline
- Multiple regression model comparison
- Deep learning implementation using DNN
- Outlier handling and log transformation
- Feature scaling and encoding
- Model evaluation using regression metrics
- Visualization of prediction performance

### 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- TensorFlow / Keras
- Matplotlib
- Seaborn
- Jupyter Notebook

### 📂 Dataset
Dataset used:
Boston Airbnb Open Data Dataset from Kaggle. 

Dataset link:
https://www.kaggle.com/datasets/airbnb/boston

The dataset contains:
- Listing information
- Pricing data
- Review statistics
- Host information
- Property attributes
- Availability information
- Room type and property type data

### ⚠️ Important Note
Running the notebook may take a long time due to:
- Large dataset preprocessing
- Feature engineering operations
- Neural network training
- Deep learning model experimentation
- Multiple model evaluations

Training duration depends on your hardware specifications, especially CPU/GPU performance.

### ⚙️ Project Workflow
- Exploratory Data Analysis (EDA)
- Data Cleaning
- Missing Value Handling
- Feature Engineering
- Feature Scaling & Encoding
- Train-Test Split
- Model Training
- Model Evaluation
- Model Comparison

### 📊 Selected Features

Numerical Features
- Accommodates
- Bedrooms
- Bathrooms
- Number of Reviews
- Availability (30)
- Review Scores Rating
- Reviews per Month
- Cleaning Fee
- Security Deposit

Categorical Features
- Room Type
- Property Type
- Neighbourhood Cleansed
- Host is Superhost
- Instant Bookable

Feature selection and preprocessing details from the project poster.

### 🧠 Models Used

#### Linear Regression
- Used as a baseline model to benchmark prediction performance and evaluate linear relationships between listing features and price.

#### Artificial Neural Network (ANN)
Implemented using:
- MLPRegressor
- One hidden layer
- 64 neurons
- Early stopping
- Regularization

#### Deep Neural Network (DNN)
Implemented using:
- Three hidden layers
- 220 → 128 → 64 neurons
- Dropout layers
- Deep learning optimization techniques

The DNN achieved the best overall performance among all models tested. :contentReference[oaicite:3]{index=3}

### 📁 Project Structure
- airbnb_price_prediction.ipynb
- presentation_poster.pptx
- README.md

### ▶️ How to Run
2️⃣ Run the Notebook

Open and run:
```
airbnb_price_prediction.ipynb
```
The notebook performs:
- Data preprocessing
- Feature engineering
- Model training
- Evaluation
- Visualization
- Model comparison

### 📈 Evaluation Metrics

The models were evaluated using:
- MSE (Mean Squared Error)
- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)
- R² Score

📌 Key Results

### Linear Regression
- Weakest overall performance
- Unable to fully capture complex pricing behavior

### ANN
- Better non-linear learning capability
- Improved prediction accuracy compared to Linear Regression

### DNN
- Best-performing model overall
- Lowest RMSE
- Highest R² score (0.652)
- Better handling of complex pricing patterns

Results summarized from the project poster.

👨‍💻 Authors
- Muhammad Afiq bin Muhd Azri Fahmi
- Ahmad Airiel Harrith bin Ahmad Zahari
- Muhammad Iqbal Hakim bin Ismail
- Anukthai Seeyakmani A/L Seeyakmani
