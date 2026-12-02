# Placement Prediction System

A machine learning-based project designed to analyze student-related data and predict placement status using classification algorithms. The project combines data preprocessing, exploratory data analysis, machine learning, and a Flask-based web interface.

## Project Overview

The Placement Prediction System explores how student data can be used to predict placement outcomes.

The project includes:
- Dataset loading and exploration
- Exploratory Data Analysis (EDA)
- Data cleaning and preprocessing
- Machine learning model development
- Model performance evaluation
- Visualizations and result generation
- Flask-based web interface

## Technologies Used

- **Programming Language:** Python
- **Web Framework:** Flask
- **Data Analysis:** Pandas, NumPy
- **Machine Learning:** Scikit-learn
- **Data Visualization:** Matplotlib
- **Development Environment:** PyCharm / Jupyter Notebook

## Project Structure

```text
PlacementPredictionSystem/
│
├── dataset/                 # Original and processed datasets
│
├── notebooks/               # Jupyter notebooks
│
├── outputs/                 # Model results, metrics and visualizations
│
├── src/                     # Data preprocessing and ML scripts
│
├── static/                  # Static web resources
│
├── templates/               # HTML templates
│
├── app.py                   # Flask application
│
├── main.py                  # Main Python entry point
│
└── README.md
```

## Project Workflow

### 1. Data Collection and Exploration
- Load the placement dataset.
- Examine dataset structure and features.
- Identify missing values.
- Perform exploratory data analysis.

### 2. Data Preprocessing
- Handle missing values.
- Encode categorical variables.
- Apply feature scaling and normalization where required.
- Prepare data for machine learning.

### 3. Machine Learning

The project contains scripts and outputs for different machine learning approaches, including:

- Linear Regression
- Ridge Regression
- Lasso Regression
- Elastic Net
- Logistic Regression
- Multinomial Logistic Regression
- Decision Tree
- Random Forest
- AdaBoost

### 4. Model Evaluation

Models are evaluated using performance measures such as:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### 5. Web Application

A Flask application provides pages for exploring the project, including:

- Home
- About
- Dataset
- Preprocessing
- Visualization
- Models
- Prediction
- Dashboard
- Reports
- Contact

## Random Forest Model Results

The saved Random Forest evaluation results report the following performance on a test set of 10,000 samples.

| Metric | Reported Result |
|---|---:|
| Accuracy | 99.82% |
| Precision | 99.82% |
| Recall | 99.82% |
| F1-score | 99.82% |

### Confusion Matrix

| Actual / Predicted | Class 0 | Class 1 |
|---|---:|---:|
| Class 0 | 3411 | 18 |
| Class 1 | 0 | 6571 |

**Note:** These are the currently saved evaluation results. Further validation is needed to check for data leakage and performance on genuinely unseen data.

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/srisoumya977-crypto/PlacementPredictionSystem.git
```

### 2. Open the project folder

```bash
cd PlacementPredictionSystem
```

### 3. Install dependencies

```bash
pip install flask pandas numpy scikit-learn matplotlib
```

### 4. Run the Flask application

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000/
```

## Future Improvements

- Validate model performance using unseen datasets.
- Improve model generalization.
- Integrate trained machine learning models with the prediction page.
- Improve the web interface and dashboard.
- Make dataset and output paths portable across systems.

## Author

**Srisoumya**

GitHub: [srisoumya977-crypto](https://github.com/srisoumya977-crypto)

---
<img width="1872" height="860" alt="image" src="https://github.com/user-attachments/assets/166cc872-f1ed-4e0d-9ebf-ec4b1144bd9a" />


*This project is developed as a learning project to explore data science, machine learning, classification algorithms, and web application development.*
