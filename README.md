Linear Regression Analysis: Academic Average vs Travel Time

Team project applying a simple linear regression model to analyze the relationship between student´s academic average and their travel time to the university.

Project Overview

This project explores whether there is a relationship between the time students spend commuting to the faculty and their academic performance.

To investigate this, a survey was conducted among students from the Actuarial Science program. The collected data was analyzed using statistical techniques and a simple linear regression model.

The objective was to determine whether longer commute times are associated with lower academic averages.

Research Question

Is there a relationship between a student's academic average and the time it takes them to travel to the faculty?

Hypothesis

Students with higher academic averages tend to have shorter commute times.

Data Collection

Data was collected through a survey with two questions:

- What is your current academic average?
- How many minutes does it take you to travel from your home to the faculty?

The survey collected responses from 65 students, excluding first-semester students since they do not yet have an academic average. 

Data Preparation

The dataset was cleaned and standardized by:

- Ensuring academic averages were recorded with two decimals
- Converting travel time values into minutes
- Removing outliers that affected the regression model

Methodology

The analysis followed these steps:

1. Data collection through surveys
2. Data cleaning and preparation
3. Exploratory data analysis
4. Implementation of a simple linear regression model
5. Evaluation of model performance

The model was implemented using Python with the following libraries:

- pandas
- numpy
- matplotlib
- sklearn
- scipy

Model Metrics

Several metrics were calculated to evaluate the model:

- Covariance
- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)
- Coefficient of Determination (R²)
- Correlation coefficient

The model obtained an R² of approximately 0.35, meaning the model explains around 35% of the observed variability in the data. 

Results

The analysis showed a negative correlation between travel time and academic average.

This suggests that students with longer commute times may tend to have slightly lower academic averages, although the relationship is relatively weak.

Visualization

The following scatter plot illustrates the relationship between the variables and the regression line.

Conclusions

The results indicate a weak negative relationship between commute time and academic performance.

However, the model does not fully explain the phenomenon, suggesting that other factors such as:

- Economic conditions
- Study habits
- Personal circumstances

may also influence academic performance.

Future research could include additional variables to build a more accurate model.

Authors
- Marelyn Carmona Gutiérrez  (coordinated data collection and analysis)
- Rodrigo Pérez Reyes  
- Oswaldo Rivera Velázquez

My Contribution
- Coordinated the survey design
- Reviewed the regression model implementation
- Assisted with data cleaning
- Prepared the LaTeX report and presentation

Tools Used
- Python
- Excel
- Statistical modeling
- Linear regression
