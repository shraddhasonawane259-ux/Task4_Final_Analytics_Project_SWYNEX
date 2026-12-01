# SWYNEX - Task 4: Final Data Analytics Case Study (TMDB Movies Analysis)

## 1. Problem Statement
The global film industry invests millions of dollars into movie production, yet box office returns vary widely. The objective of this end-to-end data analytics project is to analyze historical movie data to uncover the key drivers of box office revenue, evaluate the relationship between production budgets and financial returns, and identify audience rating and release trends to support data-driven investment decisions.

## 2. Dataset Information
- **Dataset Name:** TMDB 5000 Movies Dataset
- **Source:** Kaggle
- **Key Attributes Analyzed:** Movie Title (`title`), Production Budget (`budget`), Box Office Revenue (`revenue`), Release Date (`release_date`), Original Language (`original_language`), Audience Rating (`vote_average`), and Runtime (`runtime`).

## 3. Data Cleaning & Preparation Process (Excel & Power Query)
Before analysis, the raw dataset underwent rigorous cleaning using **Microsoft Excel & Power Query Editor**:
- **Duplicate Removal:** Identified and removed duplicate entries to ensure data integrity.
- **Missing Value Treatment:** Replaced null/empty values in text fields (`homepage`, `tagline`, `production_companies`) with standardized labels (`'Not Available'`, `'No Tagline'`).
- **Error Resolution:** Resolved `<1%` formatting and type errors in `budget`, `revenue`, `runtime`, and `popularity` by standardizing numeric values.
- **Date Standardization:** Cleaned invalid date records and formatted `release_date` uniformly for accurate time-series analysis.

## 4. Exploratory Data Analysis (EDA) & Interactive Dashboard (Power BI)
Using **Excel Pivot Tables** and **Microsoft Power BI Desktop**, an interactive dashboard (**Movie Analytics Dashboard**) was built featuring:
- **Executive KPIs:** 1,692 Analyzed Movies | $225B Total Revenue | $40.93M Average Budget | 6.24 Average Rating.
- **Dynamic Slicers:** Interactive filtering by `Release Date` and `Original Language`.
- **Core Visualizations:**
  - *Top 10 Movies by Revenue* (Clustered Bar Chart)
  - *Budget vs. Revenue Correlation* (Scatter Plot)
  - *Movie Releases Over the Years* (Line Chart)

## 5. Key Business Insights & Recommendations
1. **High-Budget Blockbuster Dominance:** Top-grossing titles like *Avatar*, *Titanic*, and *The Avengers* drive a massive share of total industry revenue ($225B), confirming strong returns for high-budget franchise films.
2. **Positive Budget-to-Revenue Correlation:** Scatter analysis confirms a positive relationship between production budget and box office earnings, though strategic marketing and story quality remain vital to avoid high-budget losses.
3. **English-Language Market Share:** English (`en`) movies overwhelmingly dominate both production volume and global box office collections compared to regional languages.
4. **Consistent Audience Reception:** Average audience ratings remain steady around **6.24 / 10**, indicating that mid-budget films often achieve high viewer satisfaction even without massive box office numbers.
5. **Industry Growth Trajectory:** Annual movie releases have grown exponentially in recent decades, highlighting increasing market competition and the need for data-backed release timing.
6.
