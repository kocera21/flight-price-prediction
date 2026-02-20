# Flight Price Prediction

A comprehensive machine learning project comparing multiple regression models (Polynomial Regression, Random Forest, and XGBoost) for predicting flight prices using linear programming optimization techniques.

**Repository**: `flight-price-prediction`

## 📋 Project Overview

This project implements and compares three different machine learning models to predict flight prices based on various features such as:
- Arrival city
- Flight duration
- Number of stops
- Other relevant flight parameters

The goal is to optimize model performance and provide insights into which techniques work best for flight price prediction.

## 🏗️ Project Structure

```
├── src/                              # Python source code
│   ├── polynomialregression.py       # Basic polynomial regression implementation
│   ├── lp_polynomialregression.py    # Linear programming polynomial regression
│   ├── randomforest.py               # Random Forest implementation
│   ├── lp_randomforest.py            # Linear programming Random Forest
│   ├── xgboost.py                    # XGBoost implementation
│   ├── lp_xgboost.py                 # Linear programming XGBoost
│   └── user_interface.py             # User interface for the project
│
├── data/                             # Dataset files
│   └── Final_Data.xlsx               # Flight pricing dataset
│
├── results/                          # Results and visualizations
│   ├── model_comparisons/            # Comparative analysis visualizations
│   │   ├── a_vs_p_*.png              # Actual vs Predicted plots
│   │   ├── residual_*.png            # Residual plots
│   │   └── [other comparison graphs]
│   └── llm_examples/                 # LLM-related visualizations/examples
│
└── docs/                             # Documentation and reports
    ├── Project_Report.pdf            # Detailed project report
    ├── Presentation.pptx             # Project presentation
    ├── Optimization_Project-Recording.mp4  # Project recording
    └── Project Final Report - Codes and Presentation.zip
```

## 🚀 Models Implemented

### 1. **Polynomial Regression**
   - Basic polynomial regression model
   - Linear programming optimized version
   - Good for understanding non-linear relationships

### 2. **Random Forest**
   - Ensemble learning approach
   - Handles non-linear patterns well
   - Linear programming optimized version

### 3. **XGBoost**
   - Gradient boosting implementation
   - High predictive accuracy
   - Linear programming optimized version

## 📊 Key Features

- **Multiple Model Comparison**: Compare performance across different algorithms
- **Visualizations**: Comprehensive plots showing:
  - Actual vs Predicted values
  - Residual analysis
  - Feature importance
  - Model performance metrics by feature
- **Interactive UI**: User interface for model interaction
- **Optimization**: Linear programming techniques for model optimization

## 🔧 Technical Stack

- **Python 3.x**
- **Pandas**: Data manipulation
- **NumPy**: Numerical computing
- **Scikit-learn**: Machine learning models
- **XGBoost**: Gradient boosting
- **Matplotlib/Seaborn**: Visualization
- **Jupyter**: Interactive notebooks

## 📖 Usage

1. **Load your data**: Place your flight pricing data in the `data/` folder
2. **Run models**: Execute the model scripts in the `src/` folder
3. **View results**: Check visualizations in the `results/` folder
4. **Use interface**: Run `user_interface.py` for interactive model exploration

## 📁 File Descriptions

### Source Code (`src/`)
- Standard implementations and LP-optimized versions of each model
- User interface for model interaction and predictions

### Data (`data/`)
- `Final_Data.xlsx`: Complete flight pricing dataset

### Results (`results/`)
- **model_comparisons**: Side-by-side comparison visualizations of all three models
- **llm_examples**: LLM-related visualizations and examples

### Documentation (`docs/`)
- Project report, presentation slides, and video recording

## 👥 Authors

- Alaattin Burak Koçer 
- Ece Adalı 
- Berken Avlanmış 

## 📝 License

This project is provided for educational purposes.

## 📧 Contact

For questions or feedback, please refer to the project documentation or presentation materials.

---

**Last Updated**: February 2026
