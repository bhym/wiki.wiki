(_from [these supmats](https://science.sciencemag.org/content/suppl/2012/10/25/science.1224836.DC1)_)

We used a Monte Carlo approach such that for each thermal tolerance curve having _n_ data points, we simulated _n_ new data points, drawn from a normal distribution such that:
* the mean of the distribution corresponds to the value of our fit at each of the original experimental temperatures, given the coefficients previously estimated for the original curve
* the standard deviation of the distribution, &#x3C3;, was obtained by adjusting the original maximum likelihood estimate, &#x3C3 (the cap is not showing because markdown), to account for uncertainty in its estimation:

<p align="center">
 <img src="https://latex.codecogs.com/png.latex?%5Chat%7B%5Csigma%7D%5E%7B2%7D%20%3D%20%5Csigma%5E%7B2%7D%20%5Csqrt%7B%28n%20-%201%29/X%7D">
</p>

where _n_ is the number of points, and _X_ is a random number drawn from the ![equation](https://latex.codecogs.com/png.latex?\chi^{2}) distribution having (n - 1) degrees of freedom

From each distribution we then calculated the  95% Ci as the range between the 2.5th and 97.5th percentiles.