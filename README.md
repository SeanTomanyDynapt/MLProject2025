# Heart Disease Prediction ML Project

A comprehensive machine learning project for predicting heart disease using various classification algorithms and neural networks.

## Project Overview

This project implements and compares multiple machine learning approaches for heart disease prediction, including:

- **Traditional ML Models**: Decision Trees, Random Forest, Gradient Boosting, XGBoost
- **Statistical Models**: Logistic Regression, Naive Bayes  
- **Support Vector Machines**: Linear, RBF, and Sigmoid kernels
- **Neural Networks**: Deep learning with TensorFlow/Keras

## Dataset

The project uses the Heart Failure Prediction dataset with 918 samples and 12 features:
- **Target Variable**: HeartDisease (0/1)
- **Features**: Age, Sex, ChestPainType, RestingBP, Cholesterol, FastingBS, RestingECG, MaxHR, ExerciseAngina, Oldpeak, ST_Slope

## Key Results

### Best Performing Models:
1. **Neural Network**: 90.15% ROC-AUC, 81.15% Accuracy
2. **Random Forest**: 89% F1-Score  
3. **Gradient Boosting**: 94% ROC-AUC, 88% Accuracy
4. **SVM (RBF)**: 83.43% Accuracy, 85.02% F1-Score

### Model Comparison Summary:
- **Tree-based models** (Random Forest, XGBoost) performed consistently well
- **Neural Networks** achieved the highest ROC-AUC score
- **Feature scaling** significantly improved non-tree-based model performance
- **Cross-validation** ensured robust performance evaluation

## Files

- `ML_projectNN.ipynb` - Main Jupyter notebook with complete analysis
- `DS340_Writeup.pdf` - Detailed project report and findings
- `heart.csv` - Heart disease dataset (loaded in notebook)

## Key Features

### Data Preprocessing
- Missing value analysis (no missing values found)
- Feature engineering with categorical and numerical preprocessing
- Label encoding for tree-based models
- One-hot encoding for non-tree-based models
- Feature scaling comparison (MinMax, Standard, Robust)

### Model Implementation
- Comprehensive hyperparameter tuning using GridSearchCV
- 5-fold stratified cross-validation for all models
- Multiple evaluation metrics: Accuracy, Precision, Recall, F1-Score, ROC-AUC
- Feature importance analysis

### Visualization
- Decision tree visualization
- ROC curves and confusion matrices
- Feature importance comparisons
- Learning curves for model analysis

## Technical Stack

- **Python 3.x**
- **Pandas & NumPy** - Data manipulation
- **Scikit-learn** - Machine learning models
- **XGBoost** - Gradient boosting
- **TensorFlow/Keras** - Neural networks
- **Matplotlib & Seaborn** - Visualization
- **Plotly** - Interactive plots

## Usage

1. Open `ML_projectNN.ipynb` in Jupyter Notebook or Google Colab
2. Run all cells to reproduce the analysis
3. The notebook includes data loading, preprocessing, model training, and evaluation
4. Results are displayed with visualizations and performance metrics

## Results Summary

The project demonstrates that ensemble methods and neural networks achieve the best performance for heart disease prediction. The comprehensive comparison shows that:

- **Feature engineering** and **proper scaling** are crucial for model performance
- **Cross-validation** provides reliable performance estimates
- **Multiple evaluation metrics** give a complete picture of model performance
- **Tree-based models** are robust and interpretable
- **Neural networks** can capture complex patterns for superior predictive performance

## Author

Sean Tomany - [GitHub Profile](https://github.com/seantomany)

## License

This project is available for educational and research purposes.
