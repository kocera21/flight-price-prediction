# Source Code

This directory contains all the Python source code for the flight price prediction project.

## Files Description

### Model Implementations

1. **polynomialregression.py** - Basic polynomial regression model implementation
2. **randomforest.py** - Random Forest regressor implementation
3. **xgboost.py** - XGBoost regressor implementation

### Linear Programming Optimized Versions

4. **lp_polynomialregression.py** - Polynomial regression with linear programming optimization
5. **lp_randomforest.py** - Random Forest with linear programming optimization
6. **lp_xgboost.py** - XGBoost with linear programming optimization

### User Interface

7. **user_interface.py** - Interactive user interface for model testing and predictions

## Usage

Run any model script individually or use the user interface for interactive model exploration:

```bash
python user_interface.py
```

## Model Comparison

All three models (Polynomial Regression, Random Forest, and XGBoost) are optimized versions of their Linear Programming variants, each with unique strengths:

- **Polynomial Regression**: Best for understanding simple non-linear patterns
- **Random Forest**: Excellent for capturing complex non-linear relationships with reduced overfitting
- **XGBoost**: High accuracy with strong generalization capabilities
