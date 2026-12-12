# Data Cleaning & Preprocessing – Uber & Rapido Driver Dataset

**Oasis Infobyte Data Analytics Internship (`OIBSIP`) – Level 1, Task 3**  
**Author:** Victory Obisike

---

## Project Overview
This project cleans and standardizes a messy 50,000-row, 33-column ride-hailing driver onboarding and performance dataset (`uber_rapido_driver_dirty.csv`) using Python in Google Colab. The workflow resolves duplicate records, disguised missing tokens, inconsistent categorical and boolean formatting, invalid phone numbers, mixed date formats, out-of-range numeric values, and missing data before exporting a clean, analysis-ready CSV.

---

## Tools & Libraries Used
* **Environment:** Google Colab
* **Language:** Python 3
* **Libraries:** `pandas`, `numpy`, `matplotlib`

---

## Data Cleaning Workflow & Key Fixes

1. **Duplicate Removal:**
   * Removed **951 exact duplicate rows** and **1,825 duplicate `driver_id` records** (preserving rows with missing IDs), reducing the dataset from **50,000** to **47,224 unique driver records**.

2. **Text & Boolean Standardization:**
   * Stripped leading/trailing whitespace across all text columns and converted disguised missing tokens (`"-"`, `"na"`, `"n/a"`, `"none"`, `"unknown"`) into standard `NaN` values.
   * Standardized inconsistent capitalization and labels across `city`, `driver_name`, `platform` (`Uber`, `Ola`, `Rapido`, `Uber & Rapido`), `vehicle_type`, `vehicle_condition` (merging `"avg"` and `"Average"`), `preferred_shift`, `document_verification`, `background_check_status`, and `interview_result`.
   * Normalized `14` mixed boolean variations (`"yes"`, `"1"`, `"Y"`, `"True"`, `"false"`, `"0"`, `"N"`, etc.) in `peak_hour_availability` and `is_currently_active` into uniform `Yes` / `No` values.

3. **Phone Number & Date Parsing:**
   * Stripped `+91-` country prefixes and non-numeric characters from `phone`, converting masked placeholders (`"XXXXXXXXXX"`) and truncated 7-digit entries into `NaN` so only valid 10-digit numbers remain.
   * Parsed heterogeneous date formats across `interview_date` and `onboarding_date` (e.g., `25.04.2021`, `02/23/22`, `26 June 2021`, ISO timestamps) into uniform `datetime` values.

4. **Numeric Type Conversion & Outlier / Sentinel Removal:**
   * Cleaned text suffixes (`"yrs"`, `"/-"`) and `"unrated"` labels in `age`, `overall_driver_rating`, and `avg_daily_earnings_INR` before converting them to numeric types.
   * Replaced impossible values and placeholder sentinels with `NaN`:
     * `age` outside `18–75` (removing negative ages and `999` placeholders)
     * `overall_driver_rating` outside `1.0–5.0`
     * `avg_daily_earnings_INR` `<= 0` or `>= 50,000` (removing negative values and `9999999` placeholders)
     * Negative counts and `99999` sentinels in `total_trips_completed`, `total_complaints`, and `total_compliments`
     * Percentages outside `0–100%` and interview scores outside `0–10`

5. **Missing Value Imputation & Visual Verification:**
   * Imputed remaining missing numeric values with each column's median and labeled missing text/categorical entries as `"Unknown"`.
   * Verified outlier removal with before-and-after boxplots (`cleaning_before_after.png`), confirming `age` spans **20.0–55.0 years** (median **38.0**) and `avg_daily_earnings_INR` spans **0.1–2,500.0 INR** (median **1,351.0**).

![Driver Age and Earnings Before vs. After Cleaning](cleaning_before_after.png)

---

## Repository Files
* `data_cleaning.ipynb` – Step-by-step Google Colab notebook with code and markdown explanations
* `cleaning_before_after.png` – Before-and-after boxplot comparison verifying outlier removal
* `uber_rapido_driver_cleaned.csv` – Final cleaned dataset (47,224 rows × 33 columns)
* `README.md` – Project documentation
