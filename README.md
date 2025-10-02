# Sales Forecasting Project

An advanced machine learning system for predicting future sales using time series analysis and XGBoost. Project completed during Algonive Internship.

## Description
This project implements a comprehensive sales forecasting solution that helps businesses predict future sales trends and optimize their inventory management. Using advanced machine learning techniques and time-series analysis, the system provides accurate sales predictions with an R² score of 0.7649.

## Features
- Time-series feature extraction (Day, Month, Year, Season patterns)
- Advanced feature engineering for temporal data
- XGBoost regression modeling
- Comprehensive model evaluation using multiple metrics
- Interactive data visualizations
- Sales pattern analysis by day of week and month

## Model Performance
- R² Score: 0.7649 (76.49% variance explained)
- Root Mean Square Error (RMSE): 1864.77
- Mean Absolute Error (MAE): 1297.55

## Dataset
The project uses a retail sales dataset containing:
- Historical sales data
- Store information
- Temporal features
- Holiday indicators

## Project Structure
```
├── data/                    # Data directory containing train, test, and store datasets
│   ├── train.csv           # Training data
│   ├── test.csv            # Test data
│   ├── store.csv           # Store information
│   └── sales_predictions.csv# Generated predictions
├── sales_forecasting.ipynb  # Main Jupyter notebook with analysis
└── requirements.txt        # Project dependencies
```

## Technical Stack
- Python 3.x
- pandas & numpy for data manipulation
- scikit-learn for data preprocessing
- XGBoost for regression modeling
- matplotlib & seaborn for visualizations

## Key Insights
- Sales patterns vary significantly by day of week
- Store type and competition distance affect sales
- Seasonal patterns identified in monthly sales
- Holiday periods show distinct sales patterns

## Setup and Installation
```bash
# Install required packages
pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter

# Run the Jupyter notebook
jupyter notebook sales_forecasting.ipynb
```

## Future Improvements
- Implement more advanced feature engineering
- Explore other algorithms (LSTM, Prophet)
- Add cross-validation for more robust evaluation
- Include weather data for better predictions

## License
MIT License
