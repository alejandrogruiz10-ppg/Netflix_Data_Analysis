# Netflix Data Analysis

## Business Objective
This project aims to understand how Netflix has evolved in terms of content strategy, focusing on the type of content available, its growth over time, and its distribution across countries and genres.

## Context
Streaming platforms compete heavily on content. Understanding what type of content dominates the platform and how it has evolved over time can provide insights into Netflix’s strategy and positioning in the market.

## Dataset Description
The dataset contains information about Netflix titles, including:

- Title
- Type (Movie / TV Show)
- Genre
- Release Year
- Rating
- Duration
- Country
- Date Added

## Data Cleaning Process
The dataset required several preprocessing steps:

- Standardization of column names (uppercase, no spaces)
- Conversion of date columns to datetime format
- Handling missing values
- Cleaning categorical variables such as genres and country
- Data type corrections for numerical and categorical columns

## Exploratory Data Analysis (EDA)

The analysis focused on identifying patterns that could explain Netflix’s content strategy:

Content Distribution  
- Comparison between Movies and TV Shows  

Release Trends  
- Number of titles released per year  

Country Analysis  
- Distribution of content production by country  

Genre Analysis  
- Most frequent genres on the platform  

Ratings Analysis  
- Distribution of content ratings  

## Key Insights

- The platform is heavily dominated by movies, suggesting a strategy focused on content volume rather than long-term series engagement  
- Content production increased significantly after 2015, indicating a shift toward aggressive expansion  
- The United States remains the primary content producer, although international content has grown over time  
- Drama and Comedy appear most frequently, likely due to their broad audience appeal  

## Business Interpretation

From a business perspective:

- Netflix prioritizes a large and diverse catalog to attract different audience segments  
- There is a clear expansion strategy focused on increasing global presence  
- The focus on popular genres suggests an effort to maximize user engagement  
- The increase in content production reflects growing competition in the streaming industry  

## Tools & Technologies

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  

## Project Structure

- NETFLIX.ipynb → Data cleaning and analysis  
- Netflix.csv → Raw dataset  
- netflix_clean.xlsx → Clean dataset  
- README.md → Project documentation  

## How to Run

1. Open the notebook in Jupyter  
2. Install required libraries:

pip install pandas numpy matplotlib seaborn  

3. Run all cells  

## Skills Demonstrated

- Data Cleaning  
- Exploratory Data Analysis (EDA)  
- Data Visualization  
- Business Insight Generation  

## What I Learned

Through this project, I strengthened my ability to clean messy datasets, explore patterns, and translate data into business insights.

I also improved my ability to structure analysis in a way that answers real-world questions rather than just generating charts.

## Author
José Alejandro Gutiérrez Ruiz
