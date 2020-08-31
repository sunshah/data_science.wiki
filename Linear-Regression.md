# Introduction
Forecasting sales is a common and essential task for the management of any business. There are a number of reasons why sales forecasting is of great importance to every business regardless of its scale. Sales forecasting methods can help businesses identify benchmarks, predict demand and manage inventory proactively, and project financial budgets. 

Machine learning can help us discover the factors that influence sales in a retail store and estimate the number of sales that it will have in the near future. In this wiki, we will investigate how we can use linear regression to predict sales.
# Linear Regression
Linear regression is a ML algorithm based on supervised learning. It performs a regression task. Regression models a target prediction value based on independent variables. It is mostly used for finding out the relationship between variables and forecasting.

It performs the task to predict a dependent variable value (y) based on one or more given independent variables (x). In other words, this regression technique estimates a linear relationship between x (input) and y (output).

Overall, linear regression is all about finding an equation of a line that almost fits the given data so that it can predict the future values.

## Hypothesis
The hypothesis is nothing but the equation of line we were talking about. The simplest form of a simple linear regression equation with one dependent and one independent variable is represented by:

> <img src="https://render.githubusercontent.com/render/math?math=y = mx %2B c">

Similarly for multiple linear regression,
> <img src="https://render.githubusercontent.com/render/math?math=y = m_1x_1 %2B m_2x_2 %2B m_3x_3 %2B ... %2B m_nx_n %2B c">  

We can rewrite this in a somewhat similar way. First, we will focus on simple linear regression:

> <img src="https://render.githubusercontent.com/render/math?math=h_{\theta}(x) = \theta_0 %2B \theta_1x">

This is a common way of writing a hypothesis in ML. Now to understand this hypothesis, we will take the example of the housing prices. Suppose you collect the size of different houses in your locality and their respective prices. The hypothesis can be represented as:

> <img src="https://render.githubusercontent.com/render/math?math=h_{\theta}(x) = base price %2B \theta_1(size of house)">

Now all we have to do is find the appropriate base price and the value of *Θ₁* based on the dataset so that we can predict the price of any house when given its size.

To say it more technically, we have to tune the values of *Θ₀* & *Θ₁* in such a way that our line fits the dataset in the best way possible. Now we need some metric to determine the ‘best’ line. We can utilize the _**cost function**_ to do just that. 

## Cost Function J(Θ)
The cost function of the linear regression is

> <img src="https://render.githubusercontent.com/render/math?math=J(\theta) = \frac{1}{2m}\sum_{i=1}^{i=m} (h_{\theta}(x) - y)^2">

We can rewrite it as,

> <img src="https://render.githubusercontent.com/render/math?math=J(\theta) = \frac{1}{2m}\sum_{i=1}^{i=m} (predicted - actual)^2">

Here *m* means the total number of examples in the dataset. In our example, *m* will be the total number of houses in the dataset. Looking at the cost function carefully, we need *predicted* values i.e *h(x)* for all *m* examples. We can utilize our hypothesis to get our *predicted values* or *predicted price*.

> <img src="https://render.githubusercontent.com/render/math?math=h_{\theta}(x) = base price %2B \theta_1(size of house)">

To calculate our cost function, what we need is *h(x)* for all *m* examples i.e *m predicted prices* corresponding to *m* houses. Now, to calculate *h(x)*, we need a *base price* and the value of *Θ₁*. 

## Explanation of Cost Function
If you look at the cost function carefully,

> <img src="https://render.githubusercontent.com/render/math?math=J(\theta) = \frac{1}{2m}\sum_{i=1}^{i=m} (h_{\theta}(x) - y)^2">

you’ll find that what we are doing is just averaging the square of the distances between predicted values and actual values over all the *m* examples. We also divide it by 2 to ease out some future calculations which we will see.
<br/>
<br/>
![Linear Regression Example](https://miro.medium.com/max/220/1*dnFljsilN6-wpo0orHg3Bw.png)

In the graph above, *m = 4*. The points on the blue line are predicted values while the red points are actual values. The green line is the distance between the actual value and the predicted value.

The cost for this line will be

> <img src="https://render.githubusercontent.com/render/math?math=J = \frac{(5-6)^2 %2B (6-5)^2 %2B (7.5-7)^2 %2B (9-10)^2}{2(4)}">

Linear Regression tries to minimize this cost by finding the proper values of *Θ₀* and *Θ₁*. How? By using Gradient Descent.

## Gradient Descent
Gradient Descent is a very important algorithm when it comes to Machine Learning. Right from Linear Regression to Neural Networks, it is used everywhere.

![Gradient Descent](https://miro.medium.com/max/189/1*3qlkq6_wWNgno2g162udzQ.png) 
<br/>  
![Gradient Descent](https://miro.medium.com/max/189/1*YEGHkUxBENGkBswPQcF91w.png)

This is how we update our weights. This update rule is executed in a loop & it helps us to reach the minimum of the cost function. The *α* is a constant learning rate.

## Understanding Gradient Descent
So basically we are updating our weight by subtracting it with the partial derivative of our cost function with respect to the weight.

![Gradient Descent](https://miro.medium.com/max/418/1*qC0s5MMe_LY4TFEyAnsGtQ.png)

How is this taking us to the minimum cost? Let’s visualize it. For easy understanding, let’s assume that *Θ₀* is 0 for now.

So the hypothesis becomes

![Hypothesis](https://miro.medium.com/max/119/1*DRG2hyI6bCTWVNJev9wqZA.png)

And the cost function

![Cost Function](https://miro.medium.com/max/260/1*iCfUr2NCQnd-1Pp2thwViA.png)

Now let’s see how the cost is dependent on the value of *Θ₁*. Since this is a quadratic equation, the graph of *Θ₁* vs *J(Θ)* will be a parabola and it will look something like this with *Θ₁* on the x-axis and *J(Θ)* on the y-axis.

![Graph](https://miro.medium.com/max/261/1*bKvOVKxuEr9E6p4wahOH-A.png)

Our goal is to reach the minimum of the cost function, which we will get when our *Θ₁* will be equal to *Θᵢ*.

Now, to start with we will randomly initialize our *Θ₁*.

![Graph](https://miro.medium.com/max/261/1*jCGprYKqkUVUdZZmHH1arw.png)

Suppose, the *Θ₁* gets initialized as shown in the figure. The cost corresponding to current *Θ₁* is equal to the blue dot on the graph.

Now, let’s update *Θ₁* using gradient descent.

![Gradient Descent](https://miro.medium.com/max/189/1*YEGHkUxBENGkBswPQcF91w.png)

We are subtracting the derivative of the cost function with respect to *Θ₁* multiplied by some constant.

![Graph](https://miro.medium.com/max/259/1*geANPO24pSzd6MuwkXVQsw.png)

The derivative of cost function with respect to *Θ₁* gives the slope of the curve at that point. Which in these case is positive. So we are subtracting positive quantity from our current value of *Θ₁*. This will force *Θ₁* to move in the left direction and slowly diverge to the value of *Θᵢ* where our cost function is minimum. 

Here comes the role of *α* which is our learning rate. It is the learning rate which decides how much we want to descent in one iteration. Also, one point to note here is that as we are moving to the minimum, the slope of the curve is also getting less steeper that means, as we are reaching the minimum value, we will be taking smaller and smaller steps.

![Graph](https://miro.medium.com/max/259/1*GBXAHp59M6M7LjPN53iQEA.png)

Eventually, the slope will become zero at the minimum of the curve and then *Θ₁* will not be updated.

Similarly, if the *Θ₁* is initialized on the left side of the minimum value,

![Graph](https://miro.medium.com/max/252/1*AgOL9owi1yRbCMmNiEGPdg.png)

The slope at this point will be negative. In gradient descent, we subtract the slope, but here slope is negative. So, the negative of negative will become positive. So we will keep on adding until it is reached where cost becomes minimum.

![Gradient Descent Depiction](https://miro.medium.com/max/600/1*iNPHcCxIvcm7RwkRaMTx1g.jpeg)

The above figure is a good depiction of gradient descent. Note how the steps are getting smaller and smaller as we are reaching the minimum. Similarly, the value of *Θ₀* will also be updated using gradient descent
## Derivative of Cost Function
We are using a derivative of the cost function in gradient descent. Let's look at what we get after differentiating it.

![Beta0](https://miro.medium.com/max/591/1*RQE3W8GM2lxlt3MS1WjMbw.png)

Similarly, for *Θ₁*,

![Beta1](https://miro.medium.com/max/591/1*-FyZrL28am05wyIOP4eTDg.png)

## Linear Regression Visualization

![Linear Regression](https://miro.medium.com/max/551/1*p3gOraOrKuOE33fmjq47Kg.gif)

In this visualization, you can see how the line is fitting to the dataset. Note that initially, the line is covering the distance very quickly. But as the cost is decreasing, the line becomes slower.

## How can we use Linear Regression for predicting sales?
To use this method you would want to start with figuring out the reasons you are forecasting, essentially what is it you want to learn and why that would be valuable. From there you figure out the factor that is being affected which in this case is the dependent variable, your sales.

Add to this the factors that impact the dependent variable, anything that influences sales. This could include variables like number of sales calls made, numbers of emails sent, number of trainings held, etc. Then, select the period of time you want to review and collect the data for the variables in question.

From there, you choose your regression model and run it after which you find any correlation between those variables.

## Pros and Cons
Regression analysis is very helpful in the sense that it helps you determine the precise variables that impact sales at any given time. In other words, this is a very reliable form of forecasting.

The downside is that while this is accurate form of forecasting, it is incredibly advanced. It is certainly not the easiest method to use. At the same time, regression analysis may not necessarily be the optimum solution for your business. To that end, it is important to know how each method works and when it works best in order to determine if and when it is most suitable.

## Should you use Regression Analysis for forecasting?
Regression analysis is a highly data driven method which is why it takes skill and regular practice to do it well. Not only will you need to refine your ability to execute it, but you need to understand the results generated.

However, if you are able to properly run your regressions, soon your business will be able to uncover valuable information about the company that can be used to drive growth in the future.

Additionally, regression analysis does not have to function as a standalone tool. Your business might very well benefit from integrating more than one methods.