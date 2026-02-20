# Results and Visualizations

This directory contains all visualization outputs from model training and evaluation.

## Subdirectories

### model_comparisons/
Contains detailed visualization comparisons across all three machine learning models:

- **a_vs_p_*.png** - Actual vs Predicted scatter plots for each model
- **actual_vs_predicted_LP_*.png** - Actual vs Predicted comparisons for LP-optimized versions
- **residual_*.png** - Residual plots showing prediction errors
- **arrival_city_LP_*.png** - Feature-specific analysis: Arrival city impact
- **flight_duration_LP_*.png** - Feature-specific analysis: Flight duration impact  
- **number_of_stops_LP_*.png** - Feature-specific analysis: Number of stops impact

### llm_examples/
Contains visualization examples related to LLM (Large Language Model) integration and analysis:

- **1-9.png/jpg** - LLM-related analysis visualizations

## Analysis Insights

These visualizations help in:
1. **Model Comparison**: Compare performance across Polynomial Regression, Random Forest, and XGBoost
2. **Error Analysis**: Using residual plots to understand prediction errors
3. **Feature Impact**: Analyzing how specific features affect model predictions
4. **Model Selection**: Determining which model performs best for different scenarios

## Viewing Results

All visualizations are saved in high quality and can be:
- Viewed directly as image files
- Included in presentations
- Used for detailed model analysis and reporting
