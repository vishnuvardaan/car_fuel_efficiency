# Fuel Efficiency Prediction

Predict car fuel efficiency (MPG) using machine learning models on the Auto MPG dataset.

## Dataset
- **Source**: `fuel_efficiency.xlsx` 
- **Records**: 392 cars after preprocessing
- **Features**: Cylinders, displacement, horsepower, weight, acceleration, model year, origin, car name

## Models Implemented
- **Artificial Neural Network (ANN)** - TensorFlow/Keras
- **Random Forest Regressor** - Scikit-learn with hyperparameter tuning

## Results
| Model | MSE | MAE | R² Score |
|-------|-----|-----|----------|
| ANN | 11.98 | 2.57 | 0.765 |
| Random Forest | 5.61 | 1.71 | 0.89 |

## Key Features
- Data preprocessing with missing value handling
- Column name cleaning for Excel compatibility
- Feature scaling and one-hot encoding
- Model comparison and visualization
- Correlation analysis and EDA

## Usage
1. Install dependencies: `numpy`, `pandas`, `tensorflow`, `scikit-learn`, `matplotlib`, `seaborn`
2. Run `fuel_efficiency_prediction.ipynb`
3. View results and model comparisons

## Files
- `fuel_efficiency_prediction.ipynb` - Main analysis notebook
- `fuel_efficiency.xlsx` - Dataset
- `README.md` - This file