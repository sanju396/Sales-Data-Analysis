# Exploratory Data Analysis (EDA) - Consumer Sales Performance

## Project Overview
This project performs a comprehensive Exploratory Data Analysis (EDA) on a transactional sales dataset containing over 11,000 records. The goal is to clean raw customer purchasing data, analyze demographics (such as gender, age, marital status, and profession), evaluate geographic performance across various regions/states, and identify top-performing product categories to provide actionable business intelligence and optimize marketing strategies.

## Key Features & Steps Included
- **Data Cleaning & Wrangling:**
  - Removed null fields (`Status`, `unnamed1`) and eliminated duplicate rows.
  - Standardized state values (handled hidden character encodings like non-breaking spaces).
  - Mapped raw categorical codes to human-readable strings (e.g., mapped genders, customized age-group buckets, and marital statuses).
  - Handled missing transaction values with mean imputation.
- **Feature Engineering:** Calculated overall transaction `Revenue` by combining order volumes with unit amounts.
- **Data Visualization & Analytics:** Utilized Seaborn and Matplotlib to construct multi-panel visualizations, bar charts, pie charts, and count plots showcasing demographic distributions, sales volumes, and revenue contributions.

## Key Insights & Conclusion
- **Top Demographics:** Unmarried female customers and Early-Career Adults (ages 26-35) make up the largest purchasing and revenue-generating base.
- **High-Performing Sectors:** Geographically, the Central Zone and the states of Uttar Pradesh, Maharashtra, and Karnataka lead in overall demand. Professionals in the IT, Healthcare, and Aviation sectors generate the highest expenditure.
- **Product Demand:** Clothing & Apparel, Food, and Electronics & Gadgets dominate as the top categories by total order volume and sales value.

## Technologies Used
- Python 3.x
- Pandas
- NumPy
- Matplotlib
- Seaborn
