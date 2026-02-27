# Taxi Revenue Analysis using Hypothesis Testing

## Problem Statement
In the taxi booking industry, maximizing driver revenue is crucial for long-term sustainability.
This project investigates whether different payment methods (Cash vs Card) significantly impact the average fare amount.

## Objective
To determine if the mean fare amount differs significantly between payment types using statistical hypothesis testing.

## Dataset
The dataset contains taxi ride information including:
- Fare amount
- Payment type
- Trip distance
- Other ride-related attributes

## Hypothesis Formulation

H0 (Null Hypothesis):
There is no significant difference in average fare amount between different payment methods.

H1 (Alternative Hypothesis):
There is a significant difference in average fare amount between different payment methods.

Significance Level (α): 0.05

## Statistical Test Used
Independent Two-Sample T-Test

Assumptions Checked:
- Normality (Shapiro Test)
- Equal Variance (Levene Test)

## Results
- Test Statistic: (write your value)
- p-value: (write your value)

If p-value < 0.05 → Reject H0
If p-value > 0.05 → Fail to Reject H0

## Business Conclusion
Based on the statistical analysis, payment method (does/does not) significantly influence fare amount.
This insight can help taxi platforms optimize pricing strategies and revenue planning.

## Tools & Libraries
- Python
- Pandas
- NumPy
- SciPy
- Matplotlib / Seaborn