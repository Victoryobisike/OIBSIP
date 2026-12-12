# Unveiling the Android App Market – Google Play Store Analysis

**Oasis Infobyte Data Analytics Internship (`OIBSIP`) – Level 2, Task 4**  
**Author:** Victory Obisike

---

## Project Overview
This project explores and analyzes a 2,263-app Google Play Store dataset using Python in Google Colab to uncover category concentration, pricing strategies, install distributions, and rating dynamics across the Android app ecosystem.

---

## Tools & Libraries Used
* **Environment:** Google Colab
* **Language:** Python 3
* **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`

---

## Data Cleaning & Preparation Workflow

1. **Initial Audit:**
   * Inspected **2,263 rows and 29 columns** (`0` exact duplicate rows) to identify data types, missing values, and string-encoded numeric fields.
2. **Type Conversion & Standardization:**
   * Converted `Installs` strings (e.g., `"10,000+"`) into clean integer values (`Installs_Clean`).
   * Parsed app `Size` strings into megabytes (`Size_MB`), converting kilobyte values (`÷ 1024`) and treating `"Varies with device"` entries as `NaN` (`2,016` valid sizes).
   * Parsed `Released` and `Last update` fields into standard `datetime` columns.
   * Retained **2,255 clean records** with complete `Category`, `Rating`, and `Installs_Clean` values, and consolidated overlapping `Education` (`965`) and `Educational` (`466`) category labels for accurate market-share comparison.

---

## Key Analytical Findings

* **Category Dominance:** Grouped **Education** accounts for **1,431 apps (63.46%)** and leads total installs (**932.28 million**), followed by **Business** (**508.72 million** total installs across 37 apps) and **Puzzle** (**105.84 million** across 80 apps).
* **Highest-Rated Niches:** **Word** (**3.90** average rating; **100,000** median installs), **Puzzle** (**3.68** average rating; **50,000** median installs), and **Casino** (**3.52** average rating) outperform high-supply categories on user rating.
* **Free vs. Paid Performance:** **Free apps** make up **87.32% (1,969 apps)** of the catalog vs. **12.68% (286 apps)** Paid (average paid price: **$3.66**, max **$24.99**). Free apps achieve a higher average rating (**2.91** vs. **1.19**), a higher median rating (**3.97** vs. **0.00**), and **1,000×** higher median installs (**10,000** vs. **10**).
* **Top-Installed Apps:** Every app in the Top 10 by install volume is **Free ($0.00)** and rated **3.76 or higher**, led by *LinkedIn: Jobs, Business News & Social Networking* (**500 million** installs, **4.37** rating) and *Masha and the Bear. Educational Games* (**100 million** installs, **4.09** rating).

![Top 10 Categories and Rating Comparison](playstore_category_rating_analysis.png)

---

## Actionable Recommendations
1. **Adopt a Free / Freemium Launch Strategy:** Launch apps free to maximize discovery and install volume, monetizing through in-app purchases or ads rather than upfront paywalls.
2. **Target High-Rating, Underserved Niches:** Prioritize categories like **Word** and **Puzzle** that pair strong user ratings with high median downloads rather than entering saturated segments without clear differentiation.
3. **Standardize Catalog Taxonomy & Rating Audits:** Merge overlapping category labels (`Education` vs. `Educational`) and separate unrated (`0.0`) listings from active ratings when benchmarking app performance.

---

## Repository Files
* `android_app_market_analysis.ipynb` – Google Colab notebook containing the full cleaning, analysis, and visualization workflow
* `playstore_category_rating_analysis.png` – Chart comparing top app categories and Free vs. Paid ratings
* `playstore_apps_cleaned.csv` – Cleaned Google Play Store dataset (2,255 rows)
* `README.md` – Project documentation
