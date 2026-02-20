# Getting Started

## Prerequisites

- Python 3.7+
- pip or conda package manager

## Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/flight-price-prediction.git
cd flight-price-prediction
```

### Step 2: Create a Virtual Environment

**Using venv:**
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

**Using conda:**
```bash
conda create -n flight-prediction python=3.9
conda activate flight-prediction
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

## Running the Models

### Option 1: Use the Interactive Interface

```bash
python src/user_interface.py
```

### Option 2: Run Individual Models

```bash
# Polynomial Regression
python src/polynomialregression.py

# Random Forest
python src/randomforest.py

# XGBoost with LP optimization
python src/lp_xgboost.py
```

## Project Structure

See the main [README.md](README.md) for detailed project structure and file descriptions.

## Data

The project uses the `Final_Data.xlsx` file located in the `data/` folder. This file contains:
- Flight features (arrival city, duration, number of stops, etc.)
- Target variable (flight price)

## Results and Visualizations

All model outputs and visualizations are saved in the `results/` folder:
- `model_comparisons/`: Comparison plots across all three models
- `llm_examples/`: LLM-related analysis visualizations

## Documentation

For more detailed information:
- Read [Project_Report.pdf](docs/Project_Report.pdf) for comprehensive analysis
- Review [Presentation.pptx](docs/Presentation.pptx) for project overview
- Watch [Optimization_Project-Recording.mp4](docs/Optimization_Project-Recording.mp4) for demonstration

## Troubleshooting

### Import Errors
Ensure all dependencies are installed:
```bash
pip install -r requirements.txt --upgrade
```

### Data Issues
Make sure `Final_Data.xlsx` is in the `data/` folder and the file path is correct in the model scripts.

### Python Version Issues
This project requires Python 3.7+. Check your version:
```bash
python --version
```

## Contributing

Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on how to contribute to this project.

## Questions?

- Check existing issues in the repository
- Review the documentation in the `docs/` folder
- Refer to code comments in `src/` files

---

Happy analyzing! 🚀
