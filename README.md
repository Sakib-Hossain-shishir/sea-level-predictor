# Sea Level Predictor

This project analyzes historical sea level data and predicts future sea level rise using linear regression. The visualization shows the trend of sea level measurements from 1880 and projects the rise through the year 2050.

This project is part of the **freeCodeCamp Data Analysis with Python Certification**.

## Overview

The script reads sea level data from a dataset provided by the Environmental Protection Agency (EPA). It generates a scatter plot of historical sea level measurements and creates two regression lines:

- A line of best fit using all available data (1880–2050)
- A line of best fit using data from 2000 onward (2000–2050)

This comparison highlights the long-term trend and the more recent acceleration in sea level rise.

## Technologies Used

- Python
- Pandas
- Matplotlib
- SciPy

## Dataset

The project uses the following dataset:

epa-sea-level.csv

Important columns include:

- **Year** – Year the measurement was recorded
- **CSIRO Adjusted Sea Level** – Adjusted sea level measurement in inches

## Output

Running the script generates a visualization saved as:

sea_level_plot.png

The plot contains:

- Scatter plot of historical sea level data
- Linear regression line using all available data
- Linear regression line using data from 2000 onward
- Proper axis labels and a descriptive title

## How to Run

Clone the repository:

git clone https:.....

Navigate to the project directory:

cd sea-level-predictor

Install dependencies:

pip install pandas matplotlib scipy

Run the script:

python sea_level_predictor.py

After running the script, the plot will be saved in the project directory.

## Project Structure

sea-level-predictor  
│  
├── epa-sea-level.csv  
├── sea_level_predictor.py  
├── sea_level_plot.png  
└── README.md  

## Author

Md Sakib Hossain  
Mechanical Engineer | Data Engineering Enthusiast
