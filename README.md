# Rainfall Prediction Classifier for Australia

This repository contains the final project for the Coursera Machine Learning course, focusing on building a rainfall prediction classifier using weather data from Australia, specifically around the Melbourne area.

## Description

The project involves exploring and performing feature engineering on a real-world weather dataset, building a classifier pipeline optimized using grid search cross-validation, evaluating the model with various performance metrics and visualizations, and implementing different classifiers (Random Forest and Logistic Regression) to compare their performance.

The goal is to predict whether it will rain today based on historical weather data up to and including yesterday, using features such as temperature, humidity, wind speed, pressure, and more.

## Prerequisites

Before running the notebook, ensure you have the following libraries installed:

- numpy
- pandas
- matplotlib
- scikit-learn
- seaborn

You can install them using pip:

```bash
pip install numpy pandas matplotlib scikit-learn seaborn
```

## Usage

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/weather-prediction-coursera.git
   cd weather-prediction-coursera
   ```

2. Open the Jupyter notebook:
   ```bash
   jupyter notebook FinalProject_AUSWeather.ipynb
   ```

3. Run the cells in the notebook sequentially to execute the data loading, preprocessing, model training, and evaluation.

## Dataset

The dataset is sourced from the Australian Government's Bureau of Meteorology and is available on Kaggle. It contains daily weather observations from 2008 to 2017 across various locations in Australia.

Key features include:
- Date
- Location
- MinTemp, MaxTemp
- Rainfall
- Evaporation, Sunshine
- Wind direction and speed
- Humidity
- Pressure
- Cloud cover
- RainToday/RainTomorrow

For this project, we focus on data from Melbourne, MelbourneAirport, and Watsonia locations, and predict RainToday (renamed from RainTomorrow) using historical data.

## Model

The project builds a machine learning pipeline with:
- Preprocessing: Standard scaling for numerical features, one-hot encoding for categorical features
- Classifiers: Random Forest and Logistic Regression
- Optimization: Grid search cross-validation with stratified k-fold

Feature engineering includes extracting seasons from dates and handling imbalanced classes.

## Results

- Random Forest achieved ~84% accuracy on the test set
- Logistic Regression was compared, with performance metrics detailed in the notebook
- Feature importance analysis highlights key predictors like humidity and pressure

## Contributing

This is a course project. For improvements or questions, feel free to open an issue or submit a pull request.

## Authors

- Jeff Grossman
- Abhishek Gagneja

## License

© IBM Corporation. All rights reserved.
