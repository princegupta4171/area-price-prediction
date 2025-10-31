# Area Price Prediction Model

A simple linear regression model to predict property prices based on area size.

## Project Overview

This project implements a machine learning model that predicts property prices using area as the primary feature. The model uses linear regression to establish a relationship between property area (in square feet) and price.

## Files

- `pro1.ipynb` - Main Jupyter notebook containing the complete analysis and model development
- `areaprice071.csv` - Dataset with area and price data (5 samples)
- `areaprice.pkl` - Trained model saved as pickle file for deployment
- `README.md` - Project documentation

## Dataset

The dataset contains 5 data points with the following structure:
- **Area**: Property area in square feet (2600-4000 sq ft)
- **Price**: Property price in currency units (550,000-725,000)

## Model Performance

The linear regression model establishes a relationship: `Price = m × Area + c`

### Sample Predictions:
- 5000 sq ft → ₹859,555
- 5600 sq ft → ₹941,027

## Usage

### Running the Notebook
```bash
jupyter notebook pro1.ipynb
```

### Using the Saved Model
```python
import pickle
model = pickle.load(open("areaprice.pkl", "rb"))
predicted_price = model.predict([[area_value]])
```

## Dependencies

- pandas
- matplotlib
- scikit-learn
- pickle (built-in)

## Installation

```bash
pip install pandas matplotlib scikit-learn
```

## Model Workflow

1. **Data Loading**: Load CSV data using pandas
2. **Data Visualization**: Scatter plot of area vs price
3. **Model Training**: Linear regression using scikit-learn
4. **Prediction**: Interactive input for area prediction
5. **Model Serialization**: Save model as pickle file

## Future Improvements

- Add more data points for better accuracy
- Include additional features (location, bedrooms, etc.)
- Implement cross-validation
- Add model evaluation metrics (R², MSE)