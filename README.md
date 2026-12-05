# Used Cars Dataset – Data Cleaning & Preprocessing

## Overview
This project focuses on preparing a used cars dataset for further analysis and machine learning. It covers the complete preprocessing workflow, starting with understanding the dataset and ending with a cleaned, structured dataset ready for future use.

## What I Worked On

### 1. Data Inspection
- Loaded and explored the used cars dataset.
- Examined dataset dimensions, column types, and structure.
- Identified missing values.
- Separated numerical and categorical features.

### 2. Data Cleaning & Preprocessing
- Removed the `New_Price` column due to its high number of missing values.
- Cleaned `Mileage`, `Engine`, and `Power` columns and converted them into numerical values.
- Handled missing numerical values using median imputation.
- Filled missing values in `Seats` using the mode.
- Encoded categorical features using label encoding and one-hot encoding.

## Dataset
- **Original dataset:** `[used_cars_data.csv](https://www.kaggle.com/datasets/ayushparwal2026/cars-dataset/data)`
- **Processed dataset:** `used_cars_cleaned.csv`

## How to Run
1. Open the notebook in Google Colab.
2. Upload `used_cars_data.csv` when prompted.
3. Run the notebook cells sequentially.
4. Download the generated cleaned dataset.

## Author
**[Mariam Helal](https://github.com/Mariam-203)**

---
*An educational project demonstrating practical data inspection, cleaning, and preprocessing techniques.*
