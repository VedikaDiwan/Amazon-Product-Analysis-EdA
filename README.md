Amazon Product Data Analysis (EDA)
Project Overview
This project performs Exploratory Data Analysis (EDA) on an Amazon
product dataset using Python. It focuses on product prices, discounts,
customer ratings, rating counts, and product categories. The notebook
uses data cleaning, summary statistics, grouping, and visualizations to
explore patterns in the dataset.
Objectives
- Load and inspect the Amazon product dataset.
- Convert price, discount, rating, and rating-count columns into
  numeric formats.
- Examine the dataset's structure and descriptive statistics.
- Identify products with the highest and lowest customer ratings.
- Check missing values, duplicate records, and unique values.
- Explore product prices and rating-count distributions.
- Compare customer ratings with discount percentages.
- Analyze product counts and average ratings across categories.
- Explore relationships among price, discount, rating, and rating
  count using a correlation heatmap.
Dataset
The notebook reads a CSV file named:

amazon.csv

The dataset must be available at the path used in the notebook. The
current notebook uses a local Windows path:

C:\Users\VEDIKA\amazon.csv

Update this path if the CSV file is stored elsewhere.

Columns referenced in the notebook include:
- product_id
- product_name
- category
- actual_price
- discounted_price
- discount_percentage
- rating
- rating_count
The full dataset schema depends on the supplied CSV file.
Tools and Libraries
- Python --- analysis
- Pandas --- data loading, cleaning, filtering, grouping, and
  sorting
- NumPy --- numerical computing
- Matplotlib --- charts and plots
- Seaborn --- statistical visualizations
Data Cleaning and Preparation
The notebook performs the following preparation steps:
1. Removes the rupee symbol and commas from actual_price, then
   converts the values to numeric form.
2. Removes the rupee symbol and commas from discounted_price, then
   converts the values to numeric form.
3. Removes the percentage symbol from discount_percentage and
   converts it to numeric form.
4. Converts rating to numeric values, coercing invalid values to
   missing values.
5. Removes commas from rating_count and converts it to numeric
   values.
6. Drops rows where rating_count is missing.
7. Fills missing rating values with the median rating.
Analysis Workflow
1. Import libraries --- import Pandas, NumPy, Matplotlib, and
   Seaborn.
2. Load the dataset --- read amazon.csv into a DataFrame.
3. Inspect the data --- display the dataset, review its information
   and column names, and generate descriptive statistics.
4. Sort products --- sort records by product_id in ascending
   order.
5. Find rating extremes --- retrieve the records with the maximum
   and minimum customer ratings.
6. Check data quality --- count missing values, inspect duplicate
   rows, and calculate unique values for each column.
7. Inspect product names and ratings --- display these two columns
   and filter product names starting with the letter A.
8. Visualize actual prices --- use a histogram with a KDE curve to
   examine the distribution of actual prices.
9. Analyze category rating counts --- group rating counts by
   category and display the first five category groups in a pie chart.
10. Find most-reviewed products --- sort by rating_count and
    visualize the first ten products.
11. Inspect the lowest rating counts --- sort by rating_count and
    visualize the last ten products.
12. Compare discounts and ratings --- use a scatter plot to examine
    discount_percentage against rating.
13. Analyze category frequency --- visualize the ten most frequent
    and ten least frequent categories.
14. Compare average category ratings --- calculate average ratings
    by category and plot the first twenty groups.
15. Compare rating distributions --- use boxplots for the five most
    frequent and five least frequent categories.
16. Explore correlations --- calculate and visualize correlations
    among actual price, discounted price, discount percentage, rating,
    and rating count.
Visualizations
The notebook includes:
- Histogram with KDE --- distribution of actual product prices.
- Pie chart --- rating-count share for the first five category groups.
- Bar chart --- ten products with the highest rating counts.
- Bar chart --- ten products from the lowest end of the rating-count
  sort.
- Scatter plot --- discount percentage versus customer rating.
- Bar charts --- ten most frequent and ten least frequent product
  categories.
- Line plot --- average rating for the first twenty category groups.
- Boxplots --- rating distributions for the five most and least
  frequent categories.
- Correlation heatmap --- relationships among selected numerical
  columns, using the Reds color map.
Notes and Limitations
- The notebook uses head() and tail() on grouped or sorted
  results. These select the first or last rows in the current
  ordering; they do not necessarily represent a ranked business
  conclusion unless the ordering is explicitly established.
- The pie chart uses the first five category groups returned by the
  grouping operation, not necessarily the five categories with the
  highest rating counts.
- The average-rating line plot uses the first twenty category groups,
  not necessarily the top twenty categories by rating.
- The second category-frequency chart uses the least frequent
  categories, although its title in the notebook says "Top 10 Product
  Categories."
- The boxplot for the least frequent categories has a title that says
  "Top 5 Categories" in the notebook.
- The notebook counts duplicate rows but does not remove them.
- The notebook is an exploratory analysis; it does not train a
  machine-learning model or make predictions.
How to Run
1. Keep EdA2 Final(1).ipynb and amazon.csv in an accessible folder.
2. Update the CSV file path in the notebook if needed.
3. Install the required packages:
   pip install pandas numpy matplotlib seaborn jupyter
4. Start Jupyter Notebook:
   jupyter notebook
5. Open EdA2 Final(1).ipynb.
6. Run the cells from top to bottom.
Project Files
- EdA2 Final(1).ipynb --- Jupyter Notebook containing the Amazon
  product EDA.
- amazon.csv --- input dataset required to run the notebook.
- README.md --- project documentation.
