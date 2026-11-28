# Zomato Data Analysis | Exploratory Data Analysis using Python

## Project Overview
This project explores a Zomato restaurant dataset using Python. The analysis focuses on restaurant categories, customer votes, ratings, online ordering, table booking, and approximate cost for two people. Pandas is used to prepare and summarize the data, while Matplotlib and Seaborn are used to visualize patterns.

## Objectives
- Inspect the dataset structure and summary statistics
- Prepare the rating and column names for analysis
- Check missing values and duplicate records
- Compare restaurant types by votes, count, average rating, and estimated cost
- Explore ratings against votes and online-ordering availability

## Tools and Libraries
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Dataset
The CSV file (`zomato_data.csv`) contains **148 rows and 7 columns**. The data is examined at restaurant-record level.

| Field | Meaning |
|---|---|
| Restaurant Name | Restaurant name |
| Online_Order | Online order availability |
| Book_Table | Table booking availability |
| Rate | Rating in x/5 format |
| Votes | Number of customer votes |
| Approx_Cost(For Two People) | Approximate cost for two |
| Listed_In(Type) | Restaurant category |

## Data Cleaning
- Converted the `Rate` field from text (e.g., `4.1/5`) to a numeric float value
- Standardized column names to lowercase
- Renamed the cost column to `Approx_cost`
- Checked for missing values and duplicates: **no missing values and no fully duplicated rows** were found

## Exploratory Data Analysis
The analysis answers ten questions using grouped summaries and visualizations:

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. Which restaurant type is most common in the dataset?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Do restaurants offering online ordering have higher ratings?
10. Which restaurant types have more records without online ordering?

## Key Findings
- **Dining** is the most common restaurant type (110 of 148 records, 74.3%) and has the most votes (20,363), followed by other (9,367), Cafes (6,434), and Buffet (3,028).
- Table booking is available in only **8 records (5.4%)**; 140 records (94.6%) do not offer it.
- **Empire Restaurant** has the highest vote count (4,884), followed by Meghana Foods (4,401).
- Ratings and votes show a **moderate positive correlation (r ≈ 0.49)**, which does not imply causation.
- Mean rating by type: other (3.91), Buffet (3.84), Cafes (3.77), Dining (3.57).
- Overall ratings: mean 3.63, median 3.7, mode 3.8, range 2.6 to 4.6.
- **Buffet** has the highest mean cost for two (671.43), followed by other (668.75), Cafes (545.65), and Dining (357.27).
- Restaurants with online ordering average **3.86** (median 3.9), compared with **3.49** (median 3.4) for those without it.
- Dining has 77 records without online ordering and 33 with it.

## Conclusion
Dining is the largest category and has the highest total votes, while Buffet has the highest average cost for two. The "other" category has the highest mean rating but includes few records. Table booking is uncommon, and online-ordering availability is associated with higher ratings in this sample. These results describe the 148 supplied records and should not be generalized to all Zomato restaurants.

## Author
**Sarita Tanwar**

[LinkedIn](https://www.linkedin.com/in/saritatanwar/) | [GitHub](https://github.com/sarita-tanwar) | [Portfolio](https://lovable.dev/projects/ece6d134-74ae-4140-a175-b375e020923b?preview-path=%2F%23projects)

[LinkedIn](https://www.linkedin.com/in/saritatanwar/) | [GitHub](https://github.com/sarita-tanwar) | [Portfolio](https://lovable.dev/projects/ece6d134-74ae-4140-a175-b375e020923b?preview-path=%2F%23projects)

