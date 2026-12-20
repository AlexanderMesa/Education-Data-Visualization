Authors: Alexander Mesa, Emory Soper

Databases: <br />
    Education Revenue from Common Core Data (CCD): https://nces.ed.gov/ccd/files.asp#Fiscal:1,LevelId:2,SchoolYearId:36,Page:1 <br />
    Education Attainment from United States Census Bureau: https://data.census.gov/table/ACSST1Y2023.S1501?q=state%20population%20by%20education <br />
    Income from SOI Tax Stats: https://www.irs.gov/statistics/soi-tax-stats-individual-income-tax-statistics-zip-code-data-soi

Datasets are read from CSV files in Datasets/{{dataset_name}} folder. The CSV files are separated by year and dataset for a total of 36 files (12x3).

Education Revenue data features: <br />
    year, state, total student membership (from previous year), total revenue, current expenditures, and average daily attendance <br />
    Note: there are also features for relative values of total revenue, current expenditures, and average daily attendance, which is that feature divided by the total student membership from previous year

Education Attainment data features: <br />
    year, state, population (18-24), less than high school graduate (18-24), population (25 or over), less than 9th grade (25 or over), 9th to 12th grade (25 or over), high school graduate or equivalent (25 or over), some college but no degree (25 or over), associate’s degree (25 or over), bachelor’s degree (25 or over), graduate or professional degree (25 or over) <br />
    Note: education levels listed include both population and percentage for that age group

Income data features: <br />
    year, state, number of returns, AGI of these income brackets: $1-$25K, $25K-$50K, $50K-$75K, $75K-$100K, $100K-$200K, $200K or more <br />
    Note: listed income brackets include both total and percentage of those returns within that income bracket

Six Features in Visualizations: <br />
    1. Total Revenue Per Student Membership <br />
    2. Current Expenditures Per Student Membership <br />
    3. Average Daily Attendance Per Student Membership <br />
    4. High School Graduation (includes equivalency) or higher (18-24) <br />
    5. Education Score (25 or higher) <br />
    6. Income Score

Three Visualizations: <br />
    Parallel Coordinates: change the year to see trends for all states within that year <br />
    Line Graph for Time Varying Visualization: change state to see time varying line graph of all the visualization features for that state <br />
    Geospatial Visualization of US Maps: two identical US maps for side-by-side comparison <br />
        Change state and attribute to see the attribute values of each state using a sequential color scale where a darker color corresponds to a higher value

Steps to Run This Project: <br />
    1. Clone this repository. <br />
    2. Run the command: `python3 -m http.server 8000` <br />
    3. In your browser (preferably Chrome), go to: http://localhost:8000/ <br />
    4. In your browser, open the folder of this project (filepath of this repository).

If you have any questions, feel free to contact me at: amesa987@gmail.com

References: <br />
Unshift: https://www.w3schools.com/jsref/jsref_unshift.asp <br />
Loading Multiple Files with Promise: http://learnjsdata.com/read_data.html <br />
Concat Arrays: https://www.w3schools.com/jsref/jsref_concat_array.asp <br />
Splice Array: https://www.w3schools.com/jsref/jsref_splice.asp#:~:text=The%20splice()%20method%20adds,method%20overwrites%20the%20original%20array <br />
Parallel Coordinates: https://d3-graph-gallery.com/graph/parallel_basic.html