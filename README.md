# Databricks_Pyspark_Project1
A short project made in Databricks using PySpark that has three steps: get and clean data, normalize and prepare features, train model 

README STEP 1
In Step1 - Get and Clean Data, i have uploaded the three data-sources and i have unified them using emp_id as an unique identifyer for every employee. 
The next step was the cleaning of the data, especially the e-mails, by eliminating special characters and residual spaces and i have standardized the values using the lowercase format.
I had to correct the types of data, transforming hire_date in date format and the numerical columns in adequate numerical types (int or double).
For the missing values, i have applied a strategy based on the mean at department level, and where even the mean was missing, i used the mean at a global level.
The last step was the dropping of duplicates, basing on emp_id and i have verified the integrity of the dataset.

README STEP 2
This step represents the normalisation and the preparation of features by creating new, relevant variables for analysis and modelling. This variables are the years spent in the company, the average technical score and the indicator for remote work.
Comparative alaysis has been made between the salary level and the technical performance and i have also identified the employees with a satisfaction level below the department average.
I have alos prepared the target variable (attrition_label) for the machine learning step.
The final dataset was saved in an optimized DELTA table in databricks that allows efficient queries and future utilzation in predictive models.
I have also applied the OPITIMIZE command on the DELTA table because I wanted to increase the performance of queries by compacting files and by optimizing data storaging.
