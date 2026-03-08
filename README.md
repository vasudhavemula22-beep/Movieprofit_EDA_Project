
Movie Profit EDA Project

Overview:

This project is an Exploratory Data Analysis (EDA) script written in Python. It analyzes a dataset of movies to uncover trends regarding production budgets, domestic and worldwide gross revenues, genres, MPAA ratings, and distributors.

The script performs data cleaning, statistical aggregation, and generates various visualizations to help understand factors that contribute to a movie's financial success.


Features:

Data Cleaning:

Removes unnecessary columns (e.g., Unnamed: 0).

Identifies and removes missing values (NaNs).

Checks for duplicate records.

Statistical Analysis:

Calculates mean, median, max, min, and variance for financial metrics.

Groups data by genre, mpaa_rating, distributor, and release_year.

Visualizations (Matplotlib):

Histogram: Distribution of Worldwide Gross.

Bar Charts:

Domestic Gross by Release Date.

Total Production Budget by Genre.

Average Domestic Gross by Distributor.

Line Chart: Mean Worldwide Gross over the years.

Pie Chart: Total Domestic Gross by MPAA Rating.

Scatter Plot: Production Budget vs. Worldwide Gross (Correlation analysis).


Prerequisites:

To run this project, you need to have Python installed along with the following libraries:

pandas

matplotlib

You can install these dependencies via pip:
pip install pandas matplotlib

Dataset:

The script requires a CSV file named movie_profit.csv. Based on the analysis code, the dataset must contain the following columns:

production_budget

domestic_gross

worldwide_gross

genre

mpaa_rating

distributor

release_date (Format expected: MM/DD/YY or similar string format)


Usage:

Download the Code: Save the provided Python script.

Prepare Data: Ensure you have the movie_profit.csv file.

Update File Path:

IMPORTANT: The script currently uses a hardcoded absolute path:
"D:/vasudha datasets and projects/movie_profit/movie_profit.csv"
'You must change this line in the code to match the location of the CSV file on your own computer.'

Example:
data = pd.read_csv("path/to/your/movie_profit.csv")

Run the Script:
python your_script_name.py

Insights Generated:
The script answers questions such as:

Which genre has the highest total production budget?

Is there a correlation between how much a movie costs to make and how much it earns globally?

Which MPAA ratings generate the most domestic revenue?

How has the mean worldwide gross changed over the years?

Which distributors have the highest average domestic gross?
