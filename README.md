# LA Crime Data Analysis (2020-2025)

This project analyzes crime data in Los Angeles from 2020 to 2025, exploring various patterns, trends, and correlations in criminal activities.

## Project Structure

```
CrimeDataAnalysis/
│
├── data/                      # Data files
│   ├── Crime_Data_from_2020_to_Present.csv   # Main crime dataset
│   └── CALOSA7URN (1).csv                    # LA unemployment data
│
├── notebooks/                 # Jupyter notebooks
│   └── IE6400_Project1_code.ipynb            # Main analysis notebook
│
├── requirements.txt           # Python dependencies
│
└── README.md                 # Project documentation
```

## Analysis Overview

The analysis includes:
1. Overall Crime Trends
2. Seasonal Patterns
3. Most Common Crime Types
4. Regional Differences
5. Correlation with Economic Factors
6. Day of the Week Analysis
7. Impact of Major Events (COVID-19)
8. Outliers and Anomalies
9. Demographic Factors
10. Future Trend Predictions

## Requirements

To run this project, you need Python and the following libraries:
```
pip install -r requirements.txt
```

## Data Sources
- LA Crime Data: Los Angeles Police Department (Download from [data.gov](https://catalog.data.gov/dataset/crime-data-from-2020-to-present))
- Unemployment Data: Federal Reserve Bank of St. Louis (FRED)

Note: Due to file size limitations, the data files are not included in this repository. Please download the crime dataset from the link above and place it in the `data/` directory before running the analysis.

## Key Findings

1. Vehicle theft is the most frequent crime in LA
2. Crime rates show seasonal patterns with peaks in January
3. Central LA has the highest crime rates
4. COVID-19 had a significant impact on crime patterns
5. Most crimes occur during night hours
6. Crime rates show a correlation with unemployment rates

## How to Run

1. Clone this repository
2. Install required packages: `pip install -r requirements.txt`
3. Navigate to the notebooks directory
4. Open and run `IE6400_Project1_code.ipynb`