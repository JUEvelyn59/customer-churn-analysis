# End-to-End Customer Churn Analysis

A comprehensive machine learning project for predicting customer churn in an e-commerce dataset. This project includes exploratory data analysis, feature engineering, multiple ML models, evaluation metrics, and deployment-ready code.

## Project Overview

This project demonstrates a complete data science workflow for customer churn prediction:

- **Data Exploration & Visualization**: Comprehensive EDA with statistical analysis and visualizations
- **Data Preprocessing**: Missing value handling, encoding, scaling, and train-test splitting
- **Feature Engineering**: Creation of new features and feature selection
- **Model Building**: Implementation and comparison of 5 ML algorithms:
  - Logistic Regression
  - Random Forest
  - XGBoost
  - LightGBM
  - Support Vector Machine (SVM)
- **Model Evaluation**: Comprehensive metrics including Accuracy, Precision, Recall, F1-Score, ROC-AUC
- **Model Interpretability**: Feature importance analysis and SHAP values
- **Deployment**: Saved models and reusable prediction functions
- **A/B Testing Framework**: Simulation framework for testing retention strategies with statistical significance testing

## Dataset

The project uses `E Commerce Dataset.xlsx` from Kaggle https://www.kaggle.com/datasets/ankitverma2010/ecommerce-customer-churn-analysis-and-prediction?resource=download for training and evaluation. The dataset contains customer information and a target variable indicating churn status.

## Requirements

Install the required packages using:

```bash
pip install -r requirements.txt
```

### Key Dependencies

- pandas >= 2.0.0
- numpy >= 1.24.0
- scikit-learn >= 1.3.0
- xgboost >= 2.0.0
- lightgbm >= 4.0.0
- matplotlib >= 3.7.0
- seaborn >= 0.12.0
- imbalanced-learn >= 0.11.0
- openpyxl >= 3.1.0
- jupyter >= 1.0.0
- shap >= 0.42.0 (optional, for model interpretability)
- scipy >= 1.10.0 (for statistical analysis and A/B testing)

## Usage

### Running the Analysis

1. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

2. **Launch Jupyter Notebook**:
   ```bash
   jupyter notebook churn_analysis.ipynb
   ```

3. **Run All Cells**: Execute the notebook cells sequentially to perform the complete analysis.

### Notebook Structure

The notebook is organized into the following sections:

1. **Data Loading & Initial Exploration**: Load and understand the dataset
2. **Exploratory Data Analysis (EDA)**: Visualize patterns and relationships
3. **Data Preprocessing**: Clean and prepare data for modeling
4. **Feature Engineering**: Create and select features
5. **Model Building**: Train multiple ML models with hyperparameter tuning
6. **Model Evaluation**: Compare model performance
7. **Visualization & Insights**: Generate insights and visualizations
8. **Business Insights**: Key findings and recommendations
9. **Deployment-Ready Code**: Save models and create prediction functions
10. **Summary**: Project summary and next steps
11. **A/B Testing Framework**: Test retention strategies with statistical analysis and visualization

### Using the Saved Model

After running the notebook, you can use the saved model for predictions:

```python
import joblib
import pandas as pd
import numpy as np

# Load the model
model = joblib.load('best_churn_model.pkl')
scaler = joblib.load('feature_scaler.pkl')
selector = joblib.load('feature_selector.pkl')

# Prepare new data (apply same preprocessing steps)
# ... preprocessing code ...

# Make predictions
predictions = model.predict(new_data)
probabilities = model.predict_proba(new_data)[:, 1]
```

## Model Performance

The notebook compares multiple models and selects the best-performing one based on ROC-AUC score. Key metrics evaluated include:

- **Accuracy**: Overall prediction correctness
- **Precision**: True positives / (True positives + False positives)
- **Recall**: True positives / (True positives + False negatives)
- **F1-Score**: Harmonic mean of precision and recall
- **ROC-AUC**: Area under the ROC curve
- **Average Precision**: Area under the precision-recall curve

## Key Features

### Advanced Components

1. **Multiple Model Comparison**: Compares 5 different algorithms
2. **Hyperparameter Tuning**: Optimizes each model's parameters using GridSearchCV/RandomizedSearchCV
3. **Class Imbalance Handling**: Uses SMOTE and class weights to handle imbalanced data
4. **Comprehensive Evaluation**: Multiple metrics with visualizations
5. **Feature Engineering**: Creates meaningful new features
6. **Model Interpretability**: Feature importance and SHAP values
7. **Deployment Ready**: Saves models and creates reusable functions
8. **A/B Testing Framework**: Simulates retention interventions with statistical significance testing, sensitivity analysis, and visualization

### Best Practices

- Proper data splitting with stratification
- Cross-validation to prevent overfitting
- Clear markdown explanations between code cells
- Reproducible code with random seeds
- Comprehensive error handling
- Documentation of assumptions and decisions

## Output Files

After running the notebook, the following files will be generated:

- `best_churn_model.pkl`: The best performing model
- `feature_scaler.pkl`: StandardScaler used for feature scaling
- `feature_selector.pkl`: Feature selector used for feature selection
- `model_metadata.json`: Metadata about the model and preprocessing steps

## Project Structure

```
Portfolio project/
├── E Commerce Dataset.xlsx          # Input dataset
├── requirements.txt                  # Python dependencies
├── churn_analysis.ipynb             # Main analysis notebook
├── README.md                        # This file
├── best_churn_model.pkl             # Saved model (generated)
├── feature_scaler.pkl               # Saved scaler (generated)
├── feature_selector.pkl             # Saved selector (generated)
└── model_metadata.json              # Model metadata (generated)
```

## Notes

- The notebook automatically identifies the churn column in the dataset
- All visualizations are publication-ready
- The analysis is reproducible with set random seeds
- Code is modular and well-commented
- The notebook handles various data types and structures automatically

## A/B Testing Framework

The notebook includes a comprehensive A/B testing framework for evaluating retention strategies:

- **Group Assignment**: Multiple strategies (top-K risk-based, random assignment)
- **Treatment Simulation**: Simulates retention interventions with configurable effect sizes
- **Statistical Analysis**: Two-proportion z-test for significance testing
- **Visualization**: Charts comparing control vs treatment groups, treatment effects, and significance
- **Sensitivity Analysis**: Tests multiple treatment effect scenarios (10%, 20%, 30%, etc.)
- **Business Reporting**: Summary reports with actionable insights and recommendations

The framework helps answer:
- Which customers should receive retention offers?
- What is the expected impact of retention strategies?
- Is the treatment effect statistically significant?
- What is the optimal treatment effect size?

## Future Improvements

1. Fine-tune the best model with additional hyperparameter optimization
2. Collect more data to improve model performance
3. Implement the model in a production environment
4. Set up monitoring and retraining pipeline
5. Create automated reports and dashboards
6. Add more advanced feature engineering techniques
7. Implement ensemble methods
8. Integrate real-time A/B testing infrastructure for production use


## Purpose 

Created as part of a portfolio project demonstrating end-to-end machine learning capabilities.

---

**Happy Analyzing! 🚀**
