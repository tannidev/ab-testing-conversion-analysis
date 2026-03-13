# A/B Testing Conversion Analysis

## Project Overview
In this project, I analyzed an A/B test to compare two groups: an **ad group** and a **PSA group**. The goal was to understand whether showing ads led to a higher conversion rate than showing a public service announcement.

I used Python to clean the dataset, calculate conversion rates, test whether the difference was statistically significant, and estimate the business impact in terms of revenue per visitor.

What I liked about this project is that it goes beyond just reporting numbers. It answers a practical business question: **Did the treatment actually make a meaningful difference?**

## Why I Did This Project
A/B testing is one of the most useful ways to make data-driven decisions. Instead of assuming one strategy works better, you can test two versions and measure the outcome.

This project was built to answer questions like:
- Did the ad group convert better than the PSA group?
- Was the difference statistically significant?
- What does the result mean in business terms?
- How can experimentation support better decision-making?

## Dataset
- **File used:** `marketing_AB.csv`
- **Source:** kaggle
- **Note:** The raw dataset is not included in this repository.

## Tools Used
- Python
- pandas
- numpy
- matplotlib
- scipy
- statsmodels
- Jupyter Notebook

## What I Did
Here’s the workflow I followed in this project:

1. Loaded the A/B testing dataset  
2. Removed an unnecessary index column  
3. Checked for missing values  
4. Checked for duplicate users  
5. Reviewed the size of each test group  
6. Counted conversions in each group  
7. Calculated conversion rates  
8. Built a contingency table  
9. Ran a Chi-Square test of independence  
10. Ran a Two-Proportion Z-Test  
11. Calculated 95% confidence intervals  
12. Estimated revenue and revenue per visitor  
13. Visualized the conversion rate difference between the two groups  

## Dataset Snapshot
From the notebook output:

- **Dataset shape:** 588,101 rows × 7 columns  
- After removing the extra index column, the analysis used:
  - `user id`
  - `test group`
  - `converted`
  - `total ads`
  - `most ads day`
  - `most ads hour`

## Data Quality Checks
Before running the analysis, I checked the dataset for common issues.

### Missing Values
The notebook showed no missing values in the main columns.

### Duplicate Users
I also checked for duplicate users and found:

- **Duplicate users:** 0

This gave confidence that the dataset was clean enough for analysis.

## Test Groups
The experiment contains two groups:

- **Ad group:** 564,577 users  
- **PSA group:** 23,524 users  

The notebook then compared conversions between these two groups.

### Conversion Counts
- **Ad group:** 14,423 conversions  
- **PSA group:** 420 conversions  

## Conversion Rate Analysis
The first key metric in the project is conversion rate.

### Conversion Rates
- **Ad group:** 2.55%  
- **PSA group:** 1.79%  

This shows that the ad group converted at a higher rate than the PSA group.

## Statistical Testing

### Chi-Square Test
I used a **Chi-Square Test of Independence** to test whether conversion was associated with the test group.

#### Result
- **Chi-Square statistic:** 54.01  
- **P-value:** 1.9989623063390075e-13  

This p-value is extremely small, which suggests that the difference in conversion rates is statistically significant.

### Two-Proportion Z-Test
I also used a **Two-Proportion Z-Test** to directly compare the conversion rates of the two groups.

#### Result
- **Z-statistic:** 7.37  
- **P-value:** 1.7052807161559727e-13  

This supports the same conclusion: the ad group performed significantly better than the PSA group.

## Confidence Intervals
To better understand the likely range of the true conversion rates, I calculated 95% confidence intervals for both groups.

- **Ad group:** 0.02513 to 0.02596  
- **PSA group:** 0.01616 to 0.01955  

These intervals support the conclusion that the ad group had a higher conversion rate.

## Revenue Impact
To connect the experiment to business value, the notebook estimated revenue using an assumed value of:

- **Price per conversion:** $299

### Estimated Revenue
- **Ad group revenue:** $4,312,477  
- **PSA group revenue:** $125,580  

### Revenue per Visitor
- **Ad group:** $7.64  
- **PSA group:** $5.34  

This shows that the ad group not only converted more often, but also generated more estimated revenue per visitor under the pricing assumption used in the notebook.

## Visualization
The notebook includes a simple bar chart comparing conversion rates between:
- **Ad**
- **PSA**

This makes the performance difference easier to understand visually.

## What This Project Shows
This project shows how A/B testing can be used to move from guesswork to evidence.

Instead of assuming ads perform better, I tested the difference using:
- conversion rate comparison
- statistical significance testing
- confidence intervals
- estimated business impact

That makes the analysis much more useful for decision-making.

## Business Takeaway
Based on this analysis, the ad treatment outperformed the PSA treatment in both conversion rate and estimated revenue per visitor.

In a real business setting, this kind of result could support decisions such as:
- continuing the stronger-performing treatment
- allocating more budget toward the better strategy
- using experimentation more often before making marketing decisions

## Limitations
This project was useful for understanding experimental analysis, but there are still a few limitations:

- the test groups are very uneven in size
- the revenue analysis is based on an assumed fixed value of $299 per conversion
- the notebook focuses on overall conversion rather than deeper subgroup analysis
- effect size and power analysis were not included in the code

These would be good next steps in a more advanced version of the project.

## Files in This Repository
- `AB_testing.ipynb` — notebook containing the A/B test analysis, statistical tests, and visualization
- `README.md` — project documentation

## How to Run
1. Open the notebook in Jupyter Notebook or JupyterLab  
2. Install the required Python libraries  
3. Place `marketing_AB.csv` in the same folder as the notebook  
4. Run the notebook cells step by step  

## Future Improvements
- Add effect size calculation
- Add statistical power analysis
- Explore results by subgroup or ad exposure level
- Add more visualizations for confidence intervals and group comparison
- Build a short business summary report for stakeholders

