# Used Cars Dataset – Data Cleaning & Preprocessing

## Overview
This project focuses on preparing a used cars dataset for further analysis and machine learning. It covers the preprocessing workflow, from understanding the dataset to producing a cleaned and structured version ready for future use.

## What I Worked On

### 1. Data Inspection
- Loaded and explored the dataset.
- Examined its dimensions, column types, and structure.
- Identified missing values.
- Distinguished numerical and categorical features.

### 2. Data Cleaning & Preprocessing
- Removed the `New_Price` column due to its high number of missing values.
- Cleaned `Mileage`, `Engine`, and `Power` and converted them into numerical values.
- Handled missing numerical values using median imputation.
- Filled missing values in `Seats` using the mode.
- Applied encoding techniques to categorical features.

## Dataset
- **Source:** [Cars Dataset – Kaggle](https://www.kaggle.com/datasets/ayushparwal2026/cars-dataset/data)
- **Original File:** `used_cars_data.csv`
- **Output File:** `used_cars_cleaned.csv`

## How to Run
1. Open the notebook in Google Colab.
2. Upload the original dataset when prompted.
3. Run the notebook cells sequentially.
4. Download the generated cleaned dataset.

## Author
**[Mariam Helal](https://github.com/Mariam-203)**

---
*An educational project demonstrating practical data inspection, cleaning, and preprocessing techniques.*
