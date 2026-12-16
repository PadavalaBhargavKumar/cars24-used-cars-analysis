# Used Car Market Analysis (Cars24 Web Scraping)

An end-to-end Python web scraping and data analytics project exploring used car listings, pricing, brands, cities, fuel types, transmissions, and ownership patterns. Data was collected directly from [Cars24](https://www.cars24.com/) across **8 brands** and **7 major Indian cities** (56 dynamically generated Brand × City URLs).

## Tools and Technologies
Python, Jupyter Notebook / Google Colab, Requests, BeautifulSoup, Pandas, NumPy, Regex, Matplotlib, and Seaborn.

## Project Workflow
1. Automated URL generation across Brands × Cities.
2. Multi-page scraping of listing cards and individual car detail pages.
3. Data cleaning, regular expressions, and numeric type conversion.
4. Feature engineering (`Car_Age`, `Price_Category`, `Mileage_Category`).
5. Exploratory data analysis and business insights.

## Dataset Summary
| Metric | Result |
|---|---:|
| Raw records | 1,280 |
| Cleaned records | 1,280 |
| Missing values after cleaning | 0 |
| Duplicate rows after cleaning | 0 |
| Brands covered | 8 |
| Cities covered | 7 |
| Visualizations | 9 |

## Key Findings
- Overall average price: ₹6.57 Lakhs.
- Bangalore has the highest average city price (₹8.10 Lakhs); Pune the lowest (₹5.89 Lakhs).
- Kia has the highest average brand price (₹9.68 Lakhs); Renault the lowest (₹3.19 Lakhs).
- Automatic cars average ₹8.13 Lakhs versus ₹5.71 Lakhs for manual cars.
- Petrol accounts for 76.48% of listings.
- First-owner vehicles make up 74.1% of listings.

## Exploratory Data Analysis
Charts are available in [`visualizations/`](visualizations/).

## Repository Structure
```text
.
├── Used_Car_Market_Analysis.ipynb
├── cars_raw.csv
├── cars_cleaned.csv
├── visualizations/
└── requirements.txt
```

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook Used_Car_Market_Analysis.ipynb
```

Run the notebook cells to reproduce the scraping, cleaning, and visualizations.
