# 🏢 Pakistan Real Estate Market Analysis (Zameen.com EDA)

## 📌 Project Overview
An end-to-end Exploratory Data Analysis (EDA) of **18,255 property listings** across Pakistan scraped from Zameen.com[cite: 23]. This project cleans raw, inconsistent real estate data and uncovers pricing trends, area valuations, and property distributions across major Pakistani cities to support data-driven real estate investment decisions[cite: 23].

**Tools & Libraries:** Python, Pandas, NumPy, Matplotlib, Seaborn, Difflib (Google Colab)[cite: 23]

---

## 🧹 Data Cleaning & Feature Engineering Pipeline
* **Dimensionality & Deduplication:** Filtered 43 empty columns down to 16 active attributes and removed 156 exact duplicate records[cite: 23].
* **Missing Value Imputation:** Dropped 8 rows missing core pricing/area fields; imputed `Bedrooms` and `Bathrooms` using property-type medians, and standardized missing auxiliary features (`Parking Spaces`, `Servant Quarters`, `Store Rooms`)[cite: 23].
* **Text & Unit Standardization:**
  * Applied fuzzy string matching (`difflib`) to standardize 84 raw city entries into clean city names[cite: 23].
  * Converted Pakistani currency text (`Thousand`, `Lakh`, `Crore`, `Arab`) into numeric `Price_PKR` and `Price_Crore`[cite: 23].
  * Standardized plot sizes (`Marla`, `Kanal`, `Sq. Yd.`) into uniform `Area_SqFt`[cite: 23].
* **Segmented Outlier Removal:** Applied IQR filtering separately for `For Sale` and `For Rent` listings (retaining **17,833 clean listings**) so luxury sale prices do not distort rental benchmarks[cite: 23].
* **Feature Engineering:** Created `Price_Per_SqFt`, `Neighborhood`, and `Desc_Word_Count`[cite: 23].

---

## 📊 Key Visual Insights

### 1. Median Price per Sq. Ft. Across Top Cities (For Sale)
![Median Price per Sq Ft](3_city_price_per_sqft_barplot.png)

### 2. Sale Price Spread by City
![City Price Boxplot](4_city_price_boxplot.png)

### 3. Property Listings by Type & Purpose
![Property Type Countplot](2_property_type_countplot.png)

### 4. Overall Sale Price Distribution & Feature Correlations
| Sale Price Distribution | Feature Correlation Heatmap |
| :---: | :---: |
| ![Price Histogram](1_price_histogram.png) | ![Correlation Heatmap](5_correlation_heatmap.png) |

---

## 📂 Repository Structure
* `Zameen_Real_Estate_EDA.ipynb` — Complete Python notebook with data cleaning functions, statistical summaries, and visualizations[cite: 23].
* `1_price_histogram.png` to `5_correlation_heatmap.png` — High-resolution (300 DPI) exported charts[cite: 23].
