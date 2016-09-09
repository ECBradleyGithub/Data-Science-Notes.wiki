Notes from Analytics Vidhya workshop


# DATA EXPLORATION
Continuous Variables:
IN EXCEL: Continuous Variables: In case of continuous variables, we generally focus on measure of central tendency and spread of data such as Mean, Median, Range, IQR and Standard Deviation. Lets implement them using Excel formulas. 
These have been obtained using the following functions:
•	COUNTA: used for counting values 
•	AVERAGE: used for calculating the mean 
•	STDEV.P: used for determining standard deviation 
•	MIN: used for minimum value 
•	QUARTILE: used for determining the quartiles 
•	MAX: used for determining the maximum value

Categorical Variable: We use frequency table to understand distribution of each category using two metrics, COUNT and COUNT% against each category
IN EXCEL: Categorical Variables: In case of categorical variables, we generally use frequency table to understand the distribution of each category. It can be measured using two metrics, Count and Count% against each category. Implement them using pivot table in excel.


# Multi-variate Analysis
Bi-variate analysis explores the relationship between two variables.
Multi-variate analysis looks at relationship of several variables. We look for association and disassociation between variables at a pre-defined significance level. 

In EXCEL: Cross-tabulation can be performed using pivot tables in excel.
Thus there can be 3 combinations of the type of the two variables:
•	categorical - categorical : use pivot table in Excel
•	continuous - continuous : use scatter plot
•	categorical - continuous : use box plot or compare mean values via pivot table


# Missing Data
Missing data in the data set can reduce the power/fit of a model or can lead to a biased model because we have not analyzed the behavior and relationship with other variables correctly.
Methods to treat missing values:
•	Mean/Median Imputation- continuous variables
•	Mode Imputations: categorical variables
•	Deleting observations having missing values
•	Using prediction model: used for any data type
IN EXCEL: 
You can follow the given steps to fill values:
Select the sheet with data
Apply auto-filter
Select a column whose values are to be filled
Use auto-filter to filter out only the blank values
Paste the value to be filled in the top row
Select all the blank cells to be filled (along with the top row with filled value)
Press Ctrl+D to duplicate the values
Repeat the above process for all data sheets and columns to be filled.

# Outliers
Outliers are observations that appear far away and divergent ffrom an overal pattern of a sample. The best way to detect outliers is through visuaklization of the dataset.
Impact of outliers:
•	Range will increase significantly
•	Outliers can bias or influence estimates 
•	Reduce the power of the statistical model
Treat outliers when they look like erroneous reads or one offs. If they look to have some pattern or information, do not chnage the values. Build another model for that population.
Methods to treat outliers:
•	Impute mean/median/mode
•	Delete observation
•	Transform and bin values
•	Treat separately

# Variable Transformation
Process of making data more useful without adding any new information
Methods of variable transformation
•	logarithm
•	square root/ cube root
•	binning (separate into labels/bins/brackets)h
•	combining categorial labels

IN EXCEL: use auto-filter on variable column, unselect categories to be kept the same, change the top value to "OTHERS" and drag down using Ctrl+D

# PREDICTIVE MODELING
Process to create statistical model for estimating & predicting the future behavior based on past data. Predictive modeling will shift probability towards extremes based on sttributes from past information.
Train dataset- past data used to train the model
Test Dataset- future data used to score the dataset
Prediction Scoring: process to estimate or predict dependent variable test data set by applying model rules
## Steps of Predictive Modeling
1. Algorithm Selection- 
	Have a dependent variable? Y= Supervised Learning, N= Unsupervised Learning
	Is dependent variable continuous? Y=Regression, N= Classification
	Unsupervised Learning= clustering
	Common algorithms: K-means, Spectral Clustering
2. Training Model-
	Process to learn relationship/coorelation between dependent and independent variables.
	Tree based algorithms
3. Prediction/Scoring
	Predict the value
Feature engineering- create new variables from existing dataset
# MODEL DEPLOYMENT/ IMPLEMENTATION
Process to serve model estimation to users
ML Algorithm Selection



