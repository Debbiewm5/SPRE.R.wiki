##  What is the question?

This is where your OT expertise comes into play.  Think about this very carefully as it will determine what you are specifically measuring, and what OT Measure you use.
Preparing data for SPRE analysis follows these steps:

A. Kindly assume that the data is of paramount importance, not the statistical model.
B. What this means is that we do not discard all missing data in order to better fit a statistical model.
C. For this personalized therapy model, we ‘impute’ missing data.

## About OT Data:
For SPRE_ OT data outcomes are given from a ratio of the actual data of interest divided by a broader OT measure in the area of interest.  This does two things: 1) It assures that each measured outcome is as broad a measure as possible of the client’s state of response to treatment and state of health in that OT area of practice for each measured outcome, and 2) That the outcome variable has a small order of magnitude (this is the difference between say the numeral 2 and 0.02).

## Impute Data

Since the outcome variable has a small order of magnitude, impute the missing data by subtracting the lowest from the highest data points around the missing value.  Then divide the result by 2 and add to the lowest value.
In short _ insert the number in the middle of the 2 values surrounding the missing value.

## Transform the Data

Transforming the data is a classical statistical technique for squishing the data either vertically or horizontally.  In the case, the data is transformed vertically so that it can be better analysed by the beginning of SPRE which is an ordinary least squares (OLS) linear regression.  Since, in many areas of OT practice, the data is all over the place, this becomes necessary to analyse the data via a linear regression technique.
In all areas of OT practice except obesity, take the square root of the ratio to transform the data.
For treatments  on the area of obesity, use the ratio alone.  This is because taking the square root would over-determine the resulting data.

## Data Format for SPRE

The outcome data must be ordered data.  To do this, create 2 columns:
A. 1st column of ratio data
B. 2nd column of session numbers
In Excel, highlight both columns together.
Then order the data either a to z (ascending), od z to a (descending)
Determining the order of the data
From ‘1) What is the Question?’ look at the data in the column of data answering your research question.  
If that data ascends from smallest to largest (from 1st to last), then order your data ascending.  The reverse is also true.  Think about this carefully when you decide what you are really measuring.

## Label the Data Columns

The ordered data columns are labeled as follows:
FData     Session

##  Final Step

Copy and paste these 2 columns into a new worksheet.
Label the worksheet so that you can find it again.
Be sure it is in your Documents folder.
Save as ‘csv’ (a comma separated value) file in Excel.
