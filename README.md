# 🏠 Bengaluru House Price Prediction

A Machine Learning project that predicts house prices in Bengaluru based on property details such as location, area type, total square feet, number of bedrooms and bathrooms.

## 🚀 Live Demo

Try the deployed application here:

**[Bengaluru House Price Prediction – Live App](https://bengaluru-house-price-predictionutmsourcechatgptcom-an3tbiz4nc.streamlit.app/)**

Enter property details and get an estimated house price instantly!

## 📸 Application Screenshots

### 1. Application Interface

![Application Interface](screenshots/app-interface.png)

### 2. House Price Prediction Result

![Prediction Result](screenshots/prediction-result.png)

## 📌 Project Overview

The objective of this project is to build a Machine Learning model that estimates house prices in Bengaluru using historical housing data.

The project includes data cleaning, exploratory data analysis, feature engineering, model training, hyperparameter tuning, model evaluation and deployment using Streamlit.

## 🎯 Project Objectives

- Analyse Bengaluru housing data.
- Clean missing, duplicate and inconsistent values.
- Convert property size and square feet values into numerical features.
- Handle categorical variables such as location and area type.
- Train a Random Forest Regression model.
- Evaluate model performance using MAE and R².
- Deploy the trained model as an interactive web application.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Streamlit
- Joblib
- Git and GitHub

## 📂 Project Structure

```text
Bengaluru-house-price-prediction/
│
├── data/
│   └── Bengaluru_House_Data.csv
│
├── screenshots/
│   ├── app-interface.png
│   └── prediction-result.png
│
├── app.py
├── train_house_price_model.py
├── house_price_utils.py
├── house_price_model.joblib
├── requirements.txt
├── README.md
│
├── residuals_vs_predicted.png
└── residual_distribution.png
```

## 📊 Dataset

The project uses the Bengaluru House Price dataset.

- Original dataset: 13,320 rows
- Original features: 9 columns
- Dataset contains property details such as location, size, total square feet, bathrooms, balconies and price.

## 🧹 Data Cleaning and Preprocessing

The following preprocessing steps were performed:

- Removed duplicate records.
- Handled missing values.
- Converted BHK values into numerical values.
- Converted square feet ranges and other area units into numerical square feet.
- Removed invalid property records.
- Handled rare locations.
- Investigated price-per-square-foot outliers.
- Prepared numerical and categorical features for model training.

## 🤖 Machine Learning Workflow

1. Loaded and explored the dataset.
2. Cleaned and preprocessed the data.
3. Selected relevant features.
4. Split the dataset into training and testing sets.
5. Built a preprocessing and Random Forest Regression pipeline.
6. Compared the model against a baseline Dummy Regressor.
7. Performed hyperparameter tuning using RandomizedSearchCV.
8. Evaluated predictions using MAE and R².
9. Analysed prediction errors and residuals.
10. Saved the trained model using Joblib.
11. Developed and deployed an interactive Streamlit application.

## 📈 Model Performance

The tuned Random Forest model achieved the following results:

| Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 32.85 lakhs |
| R² Score | 0.499 |
| Best Cross-Validation MAE | 33.54 lakhs |
| Baseline MAE | 73.65 lakhs |
| MAE Improvement over Baseline | 55.4% |

### Understanding the Results

- **MAE:** The model's average absolute prediction error is approximately ₹32.85 lakhs.
- **R² Score:** The model explains approximately 49.9% of the variation in the test dataset.
- **Baseline Comparison:** The tuned model reduced MAE by approximately 55.4% compared with the baseline model.

These results are from the model evaluation performed during development. Predictions are estimates and not guaranteed market prices.

## 🌐 Streamlit Web Application

The interactive application allows users to:

- Select a Bengaluru location.
- Choose the area type.
- Enter the number of bedrooms (BHK).
- Enter the number of bathrooms.
- Enter the total area in square feet.
- Get an estimated house price.

The application uses the saved trained model to generate predictions.

## 💻 How to Run the Project Locally

### 1. Clone the repository

```bash
git clone https://github.com/Pavithra6800/Bengaluru-house-price-prediction.git
```

### 2. Navigate to the project folder

```bash
cd Bengaluru-house-price-prediction
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the virtual environment

For Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 5. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 6. Train the Machine Learning model

```bash
python train_house_price_model.py
```

### 7. Run the Streamlit application

```bash
python -m streamlit run app.py
```

Open the local URL displayed in your terminal.

## 📚 Key Learning Outcomes

Through this project, I gained practical experience in:

- Data cleaning and preprocessing using Pandas.
- Exploratory Data Analysis.
- Feature engineering.
- Categorical encoding.
- Machine Learning pipelines.
- Random Forest Regression.
- Hyperparameter tuning.
- Model evaluation using MAE and R².
- Prediction error and residual analysis.
- Saving and loading ML models using Joblib.
- Building web applications using Streamlit.
- Version control using Git and GitHub.
- Deploying Machine Learning applications.

## 🔮 Future Improvements

- Experiment with additional regression algorithms.
- Improve model performance through further feature engineering.
- Explore additional housing-related features.
- Improve prediction reliability for different locations.
- Enhance the Streamlit application interface.

## 👩‍💻 Author

**Pavithra**

B.Tech – Artificial Intelligence and Machine Learning

GitHub: [Pavithra6800](https://github.com/Pavithra6800)

---

⭐ If you find this project interesting, feel free to explore the repository and try the live application!