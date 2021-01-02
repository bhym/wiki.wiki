# __Pearson product-moment correlation coefficient__ (_r_) 

[R psychologist interactive page](https://rpsychologist.com/correlation/)

_r_ predicts by how much y will change upon the change in x --- in standard deviation units, not in the original units. That is, when x changes by 1SD, y change is _r_ * s_y,  so that the predicted y value will be

![alt](http://latex.codecogs.com/png.latex?\inline&space;\bg_black&space;m_{y}&space;&plus;&space;r&space;s_{y}&space;)

To overcome the problem of covariance being dependent on the measurement scale, hence we standardize measures (i.e. scaling covariance by the product of standard deviations)

* ![ale](http://latex.codecogs.com/png.latex?\inline&space;\bg_black&space;r_{x,y}&space;=&space;r_{y,x})

* adding/subtracting a constant to one or both variables  does not change _r_
* multiplying both variables  by a constant does not change _r_
* multiplying one variable by a negative number change the sign of _r_

Remember The Spearman correlation (monotonic) is just the Pearson correlation (linear) using the ranks (order statistics) instead of the actual numeric values. 

If the Pearson correlation is higher just means the linear correlation is larger than the rank correlation.
This is probably due to influential observations in the tails of the distribution that have large influence relative to their ranked values. Tests of association using the Pearson correlation are of higher power when the linearity holds in the data.