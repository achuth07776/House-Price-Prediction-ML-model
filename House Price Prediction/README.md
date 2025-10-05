# House Price Prediction Model

This project implements a machine learning model to predict house prices using the Boston Housing Dataset. The model uses XGBoost, a powerful gradient boosting algorithm, to make accurate price predictions based on various housing features.

## Features

- **Data Analysis**: Exploratory data analysis to understand the dataset
- **Feature Engineering**: Handling missing values and feature selection
- **Model Training**: XGBoost Regressor for price prediction
- **Model Evaluation**: Performance metrics including Mean Absolute Error (MAE) and R-squared score
- **Visualization**: Correlation heatmap to understand feature relationships

## Dataset

The dataset contains information collected by the U.S Census Service concerning housing in the area of Boston, Massachusetts. It includes the following features:

- **CRIM**: Per capita crime rate by town
- **ZN**: Proportion of residential land zoned for lots over 25,000 sq.ft.
- **INDUS**: Proportion of non-retail business acres per town
- **CHAS**: Charles River dummy variable (1 if tract bounds river; 0 otherwise)
- **NOX**: Nitric oxides concentration (parts per 10 million)
- **RM**: Average number of rooms per dwelling
- **AGE**: Proportion of owner-occupied units built prior to 1940
- **DIS**: Weighted distances to five Boston employment centers
- **RAD**: Index of accessibility to radial highways
- **TAX**: Full-value property tax rate per $10,000
- **PTRATIO**: Pupil-teacher ratio by town
- **B**: 1000(Bk - 0.63)^2 where Bk is the proportion of blacks by town
- **LSTAT**: % lower status of the population
- **MEDV**: Median value of owner-occupied homes in $1000's (Target Variable)

## Requirements

- Python 3.6+
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- xgboost

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/house-price-prediction.git
   cd house-price-prediction
   ```

2. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. Open the Jupyter Notebook:
   ```bash
   jupyter notebook House_Price_Prediction.ipynb
   ```

2. Run all cells in the notebook to:
   - Load and explore the dataset
   - Perform data preprocessing
   - Train the XGBoost model
   - Evaluate the model's performance
   - Make predictions

## Results

The model's performance is evaluated using the following metrics:
- Mean Absolute Error (MAE)
- R-squared (R²) Score

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- The Boston Housing Dataset
- XGBoost Developers
- scikit-learn Team
