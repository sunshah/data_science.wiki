# Introduction
Forecasting sales is a common and essential task for the management of any business. There are a number of reasons why sales forecasting is of great importance to every business regardless of its scale. Sales forecasting methods can help businesses identify benchmarks, predict demand and manage inventory proactively, and project financial budgets. 

Machine learning can help us discover the factors that influence sales in a retail store and estimate the number of sales that it will have in the near future. In this wiki, we will investigate 5 different ML models used to predict sales.

1. [Linear Regression](#linear-regression)

# Linear Regression
Linear regression is a ML algorithm based on supervised learning. It performs a regression task. Regression models a target prediction value based on independent variables. It is mostly used for finding out the relationship between variables and forecasting.

It performs the task to predict a dependent variable value (y) based on one or more giving independent variables (x). In other words, this regression technique estimates a linear relationship between x (input) and y (output).

The simplest form of a simple linear regression equation with one dependent and one independent variable is represented by:

> <img src="https://render.githubusercontent.com/render/math?math=y = mx %2B c">

Similarly for multiple linear regression,
> <img src="https://render.githubusercontent.com/render/math?math=y = m_1x_1 %2B m_2x_2 %2B m_3x_3 %2B ... %2B m_nx_n %2B c">

## How can we use Linear Regression for predicting sales?
To use this method you would want to start with figuring out the reasons you are forecasting, essentially what is it you want to learn and why that would be valuable. From there you figure out the factor that is being affected which in this case is the dependent variable, your sales.

Add to this the factors that impact the dependent variable, anything that influences sales. This could include variables like number of sales calls made, numbers of emails sent, number of trainings held, etc. Then, select the period of time you want to review and collect the data for the variables in question.

From there, you choose your regression model and run it after which you find any correlation between those variables.

## Pros and Cons

## Should you use Regression Analysis for forecasting?