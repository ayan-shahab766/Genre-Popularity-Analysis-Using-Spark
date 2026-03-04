# Movie-Genre-Popularity-Analysis-Using-Spark
This project performs exploratory data analysis on a movie dataset using Apache Spark. It focuses on data cleaning, transformation, and analyzing genre trends over time.

The complete analysis is implemented in code.ipynb, and the detailed explanation is available in the accompanying report.

## Technologies Used

- Python
- Apache Spark (PySpark)
- Jupyter Notebook
- Matplotlib

## Project Workflow

1. Spark Session Initialization
2. Dataset Loading
3. Data Cleaning
  - Removed null values (name, genre)
  - Removed duplicate records
  - Filtered inappropriate/special-character entries
  - Converted datatypes (income, rating)
4. Data Transformation
  - Extracted release year
  - Split multiple genres into separate rows
5. Analysis
  - Count of movies by genre and year
  - Percentage change in genre popularity over time
6. Visualization
  - Genre trend plots

## Key Objectives

- Analyze how movie genres evolved over the years
- Identify trends in genre popularity
- Practice big data processing using Spark

## Files Included

code.ipynb – Complete implementation

Genre popularity analysis report.pdf – Detailed explanation of methodology and results

## How to Run?

- Install Apache Spark and Python dependencies
- Install dataset from Dataset link.txt 
- Open the notebook in Jupyter
- Run cells sequentially
