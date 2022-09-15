# __Pearson product-moment correlation coefficient__ (_r_)

[R psychologist interactive page](https://rpsychologist.com/correlation/)

_r_ predicts how much y will change upon the change in x --- in standard deviation units, not in the original units. That is when x changes by 1SD, y change is _r_ * s_y so that the predicted y value will be

![alt](https://latex.codecogs.com/png.image?\dpi{110}&space;\bg_white&space;m_{y}&space;&plus;&space;r&space;s_{y}&space;)

To overcome the problem of covariance being dependent on the measurement scale, hence we standardize measures (i.e. scaling covariance by the product of standard deviations)

* ![ale](https://latex.codecogs.com/png.image?\dpi{110}&space;\bg_white&space;r_{x,y}&space;=&space;r_{y,x})

* adding/subtracting a constant to one or both variables does not change _r_
* multiplying both variables by a constant does not change _r_
* multiplying one variable by a negative number change the sign of _r_

* See [this](#relationship-between-r-and-ρ)

# __Spearman's Rank correlation coefficient__ (_ρ_)

* "Cannot compute exact p-value with ties" error means that you have same-rank values within one of the two vectors, that is:
`TIES <- (min(length(unique(x)), length(unique(y))) < n)`. In this case, it is not possible to compute the significance with the AS 89 algorithm, and an asymptotic t approximation is calculated instead. You can also try with [permutation tests](https://stats.stackexchange.com/questions/50015/spearman-correlation-in-the-presence-of-many-ties-how-to-spot-a-problem)

* The distribution of the Spearman correlation is discrete, but we are evaluating its significance with a t-statistic. So we may want to perform a continuity correction, especially for small samples (`continuity=TRUE`)

* See [this](#relationship-between-r-and-ρ)

# __Relationship between__ (_r_) __and__ (_ρ_)

Remember that the Spearman correlation (monotonic) is just the Pearson correlation (linear) using the ranks (order statistics) instead of the actual numeric values.

Usually, _r_ < _ρ_. If the Pearson correlation is higher, it  means the linear correlation is larger than the rank correlation.
This is probably due to influential observations in the tails of the distribution that have a large influence relative to their ranked values. Tests of association using the Pearson correlation are of higher power when the linearity holds in the data.