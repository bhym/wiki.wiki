> **sample statistics** (_summary value based on a sample_) is an estimation of **true value** (_potential summary value based on a general population_)

***

1. There is a **sample** (_observed, usually randomly chosen, set of values of measurable quantities_) from some general **population** (_whole set of values of the same measurable quantities_). 
2. We need to make conclusions about the general population based on a sample. 
3. We compute **statistics** (_summary values of a sample_), 
4. We make reasonable assumption (with process usually called **inference**) about how these values are close to values that potentially can be computed based on whole general population. 

***

# Count proportions

A sample count proportion is not equal to the population proportion.

Count proportions (e.g. from a binomial or hypergeometric) tend to vary more when they're close to the middle (a broad range of proportions near 0.5), less when they're close to zero or one.

A count proportion is a kind of average, and like other averages, they tend to be more variable when sample sizes are small and less variable when sample sizes are large (the standard error of a mean is sqrt(σ/n) here as well, but σ is related to the true population proportion)

This means that a large difference in two sample proportions can very easily occur when the population proportions are equal if sample sizes are small, but only relatively small differences will occur when sample sizes are large. This means that sample size is critical to deciding whether a certain amount of change in proportion is indicating the population proportions differ or if it could be consistent with there being no difference in population proportions.

The observed significance level is the chance of getting a test statistic as extreme as, or more extreme than, the observed one.
The chance is computed on the basis that the null hypothesis is right.
The smaller this chance is, the stronger the evidence against the null.

The P_value of a test is the chance of getting a big test statistics ---  assuming the null hypothesis to be right. NOT THE CHANGE OF THE NULL BEING RIGHT.

# Confidence intervals

[Statistical inference by confidence intervals: Issues of interpretation and utilization](https://doi.org/10.1093/ptj/79.2.186)

[Interpreting Confidence intervals](https://rpsychologist.com/d3/ci/)

# Coefficient of determination (R**2)

![](http://latex.codecogs.com/png.latex?\inline&space;\dpi{110}&space;\bg_black&space;R^{2}&space;=&space;r^{2})

It measures the amount of variability in one variable thtat is shared by the other variable
When variables are correlated, they share a certain proportion of their variance (__explained variance__)

# Multiple testing

[Statistical test to compare multiple treatments on the same individual over time](https://stats.stackexchange.com/questions/34927/statistical-test-to-compare-multiple-treatments-on-the-same-individual-over-ti)

## α-inflation
The main problem that designers of post hoc tests try to deal with is α-inflation. This refers to the fact that the more tests you conduct at α = .05, the more likely you are to claim you have a significant result when you shouldn't have (i.e., a Type I error). Doing all possible pairwise comparisons on the above five means (i.e., 10 comparisons) would increase the overall chance of a Type I error to

`α* = 1 - (1 - α )10 = 1 - .599 = .401`

i.e., a 40.1% chance of making a Type I error somewhere among your six t-tests (instead of 5%)!! And you can never tell which are the ones that are wrong and which are the ones that are right! [This figure is a maximum, it assumes 10 independent comparisons � which they aren't fully]. Tukey's HSD, and the other tests, try to overcome this problem in various ways.

The overall chance of a Type I error rate in a particular experiment is referred to as the experiment-wise error rate (sometimes called Family-wise error rate). In the above example, if you wanted to make all possible pairwise comparisons amongst the five means the experiment-wise error rate would be 40.1%. Each comparison used an error rate of 5% but by the time we did ten comparisons, the overall chance of making a Type I error increased to 40.1%.

