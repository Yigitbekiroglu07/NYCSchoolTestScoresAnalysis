# NYC School Test Scores Analysis

## Project Overview

This project focuses on Exploratory Data Analysis (EDA) of SAT (Scholastic Assessment Test) performance across public high schools in New York City (NYC).

Using Python and Pandas, the project analyzes school-level SAT scores to identify high-performing schools, examine mathematics performance, and compare SAT score distributions across NYC boroughs.

## Dataset

The dataset (`schools.csv`) contains information about 375 NYC public high schools and includes the following 7 columns:

| Column | Description |
|---|---|
| `school_name` | Name of the school |
| `borough` | NYC borough where the school is located |
| `building_code` | School building identifier |
| `average_math` | Average mathematics SAT score |
| `average_reading` | Average reading SAT score |
| `average_writing` | Average writing SAT score |
| `percent_tested` | Percentage of students who took the SAT |

Each SAT section has a maximum score of 800.

## Objectives

The analysis addresses three main questions:

1. **Which schools are best for mathematics?**
   - Identifies schools with an average mathematics SAT score of at least 640.
   - Sorts the results in descending order.

2. **Which are the top 10 performing schools?**
   - Calculates the total SAT score by adding mathematics, reading, and writing scores.
   - Identifies the 10 schools with the highest total SAT scores.

3. **Which NYC borough has the highest standard deviation in total SAT scores?**
   - Groups schools by borough.
   - Calculates the number of schools, average total SAT score, and standard deviation for each borough.
   - Identifies the borough with the greatest variation in SAT performance.

## Key Findings

- **Best Mathematics Performance:** Stuyvesant High School ranks first with an average mathematics score of 754.
- **Top Overall Performance:** Stuyvesant High School also has the highest total SAT score, with 2,144 points.
- **Highest Score Variation:** Manhattan has the highest standard deviation in total SAT scores, at 230.29 points, across 89 schools.

## Tools & Technologies

- Python
- Pandas
- Jupyter Notebook

## Project Structure

```text
NYCSchoolTestScoresAnalysis/
│
├── notebook.ipynb
├── schools.csv
├── schoolbus.jpg
└── README.md
```

## How to Run

1. Clone this repository:

```bash
git clone https://github.com/Yigitbekiroglu07/NYCSchoolTestScoresAnalysis.git
```

2. Navigate to the project directory:

```bash
cd NYCSchoolTestScoresAnalysis
```

3. Install the required library:

```bash
pip install pandas jupyter
```

4. Open the Jupyter Notebook:

```bash
jupyter notebook notebook.ipynb
```

## Learning Outcomes

Through this project, I practiced:

- Loading and exploring datasets using Pandas.
- Filtering and sorting data.
- Creating new columns using arithmetic operations.
- Grouping data with `groupby()`.
- Calculating descriptive statistics using `agg()`.
- Identifying patterns and comparing school performance.

---

**Project Source:** DataCamp – NYC School Test Scores Analysis
