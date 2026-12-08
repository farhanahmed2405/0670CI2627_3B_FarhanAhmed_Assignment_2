# Exploratory Data Analysis & Feature Engineering: Flight Price Prediction

This repository contains an end-to-end Exploratory Data Analysis (EDA) and Feature Engineering pipeline for the **Flight Price Prediction** dataset (`Clean_Dataset.csv`). The workflow inspects data quality, visualizes key pricing drivers, engineers temporal and numerical features, encodes categorical variables, and exports a fully numeric, modeling-ready dataset.

---

## Project Structure

```text
.
├── Clean_Dataset.csv                              # Raw input dataset (300,153 rows × 12 columns)
├── Flight_Price_EDA_Feature_Engineering-v2.ipynb  # Executed Jupyter Notebook with EDA & feature engineering
├── flight_price_cleaned_engineered.csv            # Final cleaned & encoded dataset (300,153 rows × 26 columns)
└── README.md                                      # Project documentation
```

---

## Dataset Overview

- **Source:** [Kaggle – Flight Price Prediction](https://www.kaggle.com/datasets/shubhambathwal/flight-price-prediction) (`Clean_Dataset.csv`)
- **Dimensions:** `300,153` rows × `12` columns
- **Target Variable:** `price` (Flight ticket price; range `1,105` to `123,071`, mean `20,889.66`, median `7,425.00`)
- **Raw Features:** `Unnamed: 0`, `airline`, `flight`, `source_city`, `departure_time`, `stops`, `arrival_time`, `destination_city`, `class`, `duration`, `days_left`

---

## Workflow Summary

1. **Data Loading & Initial Inspection:** Loaded `Clean_Dataset.csv` and inspected schema, data types, descriptive statistics, and category cardinality.
2. **Data Quality Assessment:**
   - Verified **0 missing values** and **0 exact duplicate rows**.
   - Removed the redundant CSV index column (`Unnamed: 0`).
   - Audited IQR outliers in `price` (123 high-end Business fares) and `duration` (2,110 long-layover itineraries) and retained them as legitimate domain values.
3. **Exploratory Data Analysis (EDA):** Visualized fare distributions, airline and cabin class tiers, source/destination corridors, stop counts, departure/arrival windows, booking lead time (`days_left`), travel duration, and feature correlations.
4. **Temporal & Lead-Time Feature Engineering:**
   - Mapped `departure_time` and `arrival_time` into ordered numeric slots (`0 = Early_Morning` through `5 = Late_Night`).
   - Added a binary `is_last_minute` indicator (`days_left <= 7`) to capture short-notice booking surges.
5. **Stops & Duration Transformation:**
   - Mapped `stops` (`zero`, `one`, `two_or_more`) to ordinal integers (`0`, `1`, `2`).
   - Converted decimal `duration` (hours) into integer `duration_mins` (`50` to `2,990` minutes).
   - Dropped high-cardinality `flight` identifiers (`1,561` unique codes) to prevent sparsity and overfitting.
6. **Categorical Feature Encoding:**
   - Binary-encoded `class` (`Economy = 0`, `Business = 1`).
   - Applied One-Hot Encoding (`OneHotEncoder`) to nominal features (`airline`, `source_city`, `destination_city`), generating 18 binary columns while keeping `price` unencoded.
7. **Final Dataset Validation & Export:** Confirmed **0 missing values**, **0 remaining object/string columns**, and intact row alignment (`300,153` rows × `26` `int64` columns) before exporting to `flight_price_cleaned_engineered.csv`.

---

## Key EDA Insights

- **Cabin Class Dominates Pricing:** Ticket prices form a bimodal distribution driven by cabin class—**Business** flights (median `53,164`) are nearly 9× more expensive than **Economy** flights (median `5,772`), with a `0.94` correlation to `price`.
- **Carrier Tiering:** **Vistara** and **Air_India** have the highest overall fares because they are the only carriers offering Business-class inventory; within Economy alone, median fares range from `3,276` (AirAsia) to `6,461` (Vistara).
- **Stop Count Impact:** One-stop flights represent `83.6%` of all flights, while non-stop flights consistently have the lowest median fare (`4,499`).
- **Booking Lead Time (`days_left`):** Fares surge sharply when booked `1–3` days before departure (medians `15,163–18,017.50`) and stabilize around `5,800–6,000` when booked `45–49` days in advance.
- **Off-Peak Savings:** `Late_Night` departures (`4,499` median) and `Late_Night` arrivals (`4,867` median) are noticeably cheaper than peak `Morning` and `Evening` slots.

---

## Requirements & How to Run

### Prerequisites
Install Python 3.8+ and the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### Execution
1. Ensure `Clean_Dataset.csv` is in the same directory as `Flight_Price_EDA_Feature_Engineering-v2.ipynb`.
2. Launch Jupyter Notebook:
   ```bash
   jupyter notebook Flight_Price_EDA_Feature_Engineering-v2.ipynb
   ```
3. Run all cells (`Kernel -> Restart & Run All`) to reproduce all visualizations, validation checks, and the exported `flight_price_cleaned_engineered.csv` file.
