# Dataset

## Files

### Final_Data.xlsx
The complete flight pricing dataset used for all model training and evaluation.

**Contents:**
- Flight features (arrival city, duration, number of stops, etc.)
- Target variable (flight price)
- Data points: Complete flight records for analysis

## Dataset Features

This dataset contains comprehensive flight information for building predictive models:

- **Arrival City**: Destination airport/city
- **Flight Duration**: Length of flight in hours/minutes
- **Number of Stops**: Number of intermediate stops
- **Price**: Flight ticket price (target variable)
- *Additional features as contained in the Excel file*

## Data Processing

Before using the data:
1. Load with pandas: `df = pd.read_excel('Final_Data.xlsx')`
2. Check for missing values
3. Perform feature encoding as needed
4. Split into training/testing sets

## Usage in Models

The data is used by all three model implementations:
- src/polynomialregression.py
- src/randomforest.py
- src/xgboost.py

And their LP-optimized variants.
