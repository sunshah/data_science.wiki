# What is time series?  
A time series is simply a series of data points ordered in time. In a time series, time is often the independent variable and the goal is usually to make a forecast for the future. There are other aspects, however, that come into play when dealing with time series. A quick description of a time series should be in the form of:
- **Stationarity**: Is it stationary?
- **Seasonality**: Is there seasonality?
- **Autocorrelation**: Is the target variable autocorrelated?

# Autocorrelation
Informally, autocorrelation is the similarity between observations as a function of the time lag between them.  
<br/>
![Example of an autocorrelation plot](https://miro.medium.com/max/700/1*F5wTJgw8dpteJssJVGXPcg.png)  
<br/>
Above is an example of an autocorrelation plot. Looking closely, you realize that the first value and the 24th value have a high autocorrelation. Similarly, the 12th and 36th observations are highly correlated. This means that we will find a very __*similar*__ value at every 24 unit of time.

# Seasonality
Seasonality refers to periodic fluctuations. For example, electricity consumption is high during the day and low during night, or online sales increase during Christmas before slowing down again.
<br/>
<br/>
![Example of seasonality](https://miro.medium.com/max/700/1*po-ZfwDPLCS5cIQBG_S-lA.png)
<br/>
As you can see above, there is a clear daily seasonality. Every day, you see a peak towards the evening, and the lowest points are the beginning and the end of each day.  

**Note**: Seasonality can also be derived from an autocorrelation plot if it has a sinusoidal shape, such as the prior example of an autocorrelation plot. Simply look at the period, and it gives the length of the season.

# Stationarity
Stationarity is an important characteristic of time series. A time series is said to be stationary if its statistical properties do not change over time. In other words, it has **constant mean and variance**, and covariance is independent of time.
<br/>
<br/>
![Example of stationarity](https://miro.medium.com/max/700/1*xwMPhair-k-djWtULbEObQ.png)  
Looking again at the same plot, we see that the process above is stationary. The mean and variance do not vary over time.  

Ideally, we want to have a stationary time series for modelling. Of course, not all of them are stationary, but we can make different transformations to make them stationary.

# How to test if a process is stationarity
You may have noticed in the title of the plot above *Dickey-Fuller*. This is the statistical test that we run to determine if a time series is stationary or not.

The Dickey-Fuller test test the null hypothesis that a unit root is present.

If it is, then p > 0, and the process is not stationary.

Otherwise, p = 0, the null hypothesis is rejected, and the process is considered to be stationary.

As an example, the process below is not stationary. Notice how the mean is not constant through time.  
<br/>
![Example of a non-stationary process](https://miro.medium.com/max/700/1*glPAXrlIM2jqMRh-hbACnQ.png)

# Modeling time series
There are many ways to model a time series in order to make predictions. We will review the following:
- Moving average
- Exponential smoothing
- ARIMA

## Moving average
In time series analysis, the moving-average model is a common approach for modeling time series. The moving-average model specifies that the next observation is the mean of all past observations.

The moving average can be used to identify interesting trends in the data. We can define a *window* to apply the moving average model to *smooth* the time series, and highlight different trends.  
<br/>
![Example of moving average in a 24hr window](https://miro.medium.com/max/700/1*Vbuys1TqjbgBD6zTwXX8pQ.png)  
In the plot above, we applied the moving average model to a 24h window. The green line *smoothed* the time series, and we can see that there are 2 peaks in a 24h period.

Of course, the longer the window, the *smoother* the trend will be. Below is an example of moving average on a smaller window.
<br/>
<br/>
![Example of moving average in a 12hr window](https://miro.medium.com/max/700/1*WZOyzZewXwKOhJBbN82kfg.png)

## Exponential smoothing
Exponential smoothing uses a similar logic to moving average, but this time, a different *decreasing* weight is assigned to each observations. In other words, *less importance* is given to observations as we move further from the present.

Mathematically, exponential smoothing is expressed as:  
<br/>
![Exponential smoothing expression](https://miro.medium.com/max/700/1*d8UsN4g3URJAaaEzD-zyZA.png)  
Here, *alpha* is a **smoothing factor** that takes values between 0 and 1. It determines how *fast* the weight decreases for previous observations.    
<br/>  
![Example of exponential smoothing](https://miro.medium.com/max/700/1*nJyUcWKFrkUTFo6NPnz7gA.png)  
From the plot above, the dark blue line represents the exponential smoothing of the time series using a smoothing factor of 0.3, while the orange line uses a smoothing factor of 0.05.

**Note**: The *smaller* the smoothing factor, the *smoother* the time series will be. This makes sense, because as the smoothing factor approaches 0, we approach the moving average model. 

## Double exponential smoothing
Double exponential smoothing is used when there is a trend in the time series. In that case, we use this technique, which is simply a recursive use of exponential smoothing twice.

Mathematically:
<br/>
![Double exponential smoothing expression](https://miro.medium.com/max/700/1*Ng9wsOnjHu8FAse6ba2mwg.png)  
Here, *beta* is the **trend smoothing factor**, and it takes values between 0 and 1.

Below, you can see how different values of *alpha* and *beta* affect the shape of the time series.
<br/>
<br/>
![Example of double exponential smoothing](https://miro.medium.com/max/700/1*DukUfTnknV3HirlKJAkwWQ.png)

## Triple exponential smoothing
This method extends double exponential smoothing, by adding a **seasonal smoothing factor**. Of course, this is useful if you notice seasonality in your time series.

Mathematically, triple exponential smoothing is expressed as:
<br/>
![Triple exponential smoothing expression](https://miro.medium.com/max/700/1*073NrrolK3xB-sP0gI4Hxw.png)  
Where *gamma* is the seasonal smoothing factor and *L* is the length of the season.

## Seasonal autoregressive integraded moving average model (SARIMA)
SARIMA is actually the combination of simpler models to make a complex model that can model time series exhibiting non-stationary properties and seasonality.

At first, we have the **autoregression model AR(p)**. This is basically a regression of the time series onto itself. Here, we assume that the current value depends on its previous values with some lag. It takes a parameter **p** which represents the maximum lag. To find it, we look at the partial autocorrelation plot and identify the lag after which most lags are not significant.

In the example below, **p** would be 4.  
<br/>  
![Example of a partial autocorrelation plot](https://miro.medium.com/max/695/1*IWaUD1V9xWPkQ0F7Pn9MEA.png)  

Then, we add the **moving average model MA(q)**. This takes a parameter **q** which represents the biggest lag after which other lags are not significant on the autocorrelation plot.

Below, **q** would be 4.  
<br/>  
![Example of an autocorrelation plot](https://miro.medium.com/max/691/1*cbrBuVysbX1sB5-dVV-pzA.png)  

After, we add the **order of integration I(d)**. The parameter **d** represents the number of differences required to make the series stationary.

Finally, we add the final component: **seasonality S(P, D, Q, s)**, where: 
- **s** is simply the season’s length.
- Parameters **P** and **Q** are the same as **p** and **q**, but for the seasonal component. 
- **D** is the order of seasonal integration representing the number of differences required to remove seasonality from the series.

Combining all, we get the **SARIMA(p, d, q)(P, D, Q, s)** model.

**The main takeaway is**: Before modeling with SARIMA, we must apply transformations to our time series to remove seasonality and any non-stationary behaviors.
