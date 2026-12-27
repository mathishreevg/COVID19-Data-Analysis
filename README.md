# COVID-19 Data Analysis and Prediction

## Project Overview

This project focuses on analyzing COVID-19 data and developing machine learning models to predict next-day new confirmed cases in India.

The project uses historical COVID-19 data from the Johns Hopkins University CSSE COVID-19 Data Repository. Data analysis, visualization, feature engineering, and machine learning techniques are applied to understand COVID-19 trends and support healthcare planning.

## Objectives

- Perform exploratory data analysis on COVID-19 datasets.
- Analyze confirmed cases, deaths, and recoveries in India.
- Understand daily and monthly COVID-19 trends.
- Develop machine learning models to predict next-day confirmed cases.
- Compare different machine learning algorithms.
- Provide recommendations for the government health department.

## Dataset

**Source:** Johns Hopkins University CSSE COVID-19 Data Repository.

The datasets used include:
- Global Confirmed Cases
- Global Deaths
- Global Recovered Cases

**Analysis Period:** January 22, 2020 to September 21, 2020.

**Selected Country:** India.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Machine Learning Models

Three regression algorithms were implemented:

1. Random Forest Regressor
2. Linear Regression
3. Decision Tree Regressor

## Model Performance

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Random Forest | 21503.21 | 25369.54 | -2.4798 |
| Linear Regression | 3962.72 | 5543.48 | 0.8339 |
| Decision Tree | 20477.43 | 24439.42 | -2.2293 |

**Best Performing Model:** Linear Regression.

## Key Findings

- COVID-19 confirmed cases increased significantly during the analysis period.
- Daily case trends showed considerable fluctuations.
- Linear Regression performed better than the other two evaluated models.
- The model achieved an R² score of 0.8339 on the selected test dataset.

## Recommendations

- Improve hospital infrastructure and ICU capacity planning.
- Ensure adequate medical resources and oxygen availability.
- Strengthen testing and disease surveillance.
- Improve healthcare workforce preparedness.
- Use data-driven approaches for healthcare planning.

## Project Structure

```text
COVID19-Data-Analysis/
│
├── COVID19_Analysis_Final.ipynb
├── dataset/
│   ├── time_series_covid19_confirmed_global.csv
│   ├── time_series_covid19_deaths_global.csv
│   └── time_series_covid19_recovered_global.csv
│
└── README.md
```

## How to Run

1. Clone this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Ensure the dataset folder is in the correct location.
5. Run the notebook cells sequentially.

## Conclusion

This project demonstrates the application of data analysis and machine learning techniques to historical COVID-19 data. Among the three evaluated regression models, Linear Regression achieved the best performance on the selected testing dataset.

The analysis provides useful insights into COVID-19 trends and potential support for healthcare planning.

## Disclaimer

This project is developed for educational and analytical purposes using historical COVID-19 data. Predictions are not intended to replace official public health information or medical advice.
