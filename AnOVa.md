_aov() is used for Single factor Analysis of variance (many samples against know mean)_

### Aim
To test the null hypotheses 

H 0 : μ1 = μ 2 = ... = μ k

 where k is the number of experimental groups, or samples, a standard method is to carry out an analysis of variance (Zar, 1999).

### Assumptions
* Residuals are independently, identically, and normally distributed.
* Groups have the same variance (homoscedasticity) and observation among groups are independent

independence must be know a priori
* for testing normality of residuals:  `data$residuals` (from `aov())`  is used with `qqplot()` / `qqline()` or `shapiro.test()`
* for testing homoscedaisticity: [`bartlett.test(y~x data=data)`](http://www.instantr.com/2012/12/12/performing-bartletts-test-in-r/)

### Two-factors case

use `a ~ b *c` in `aov()`; `interaction.plot(data$b, data$c, data$a, trace.label=c_label)` for graphical analysis

### Post-hoc
If AoV went well (H_0 is false), we may want to know how means differs.
To do so, we use multiple comparison methods:

* Turkey (or Honestly Significant Difference) test: TukeyHSD()
* Least significant difference (LSD) test with `agricolae` package: `LSD.test`

### Nuisance factor
Sometimes, we have to include the effect of unwanted variables(i.e. light on plant studies when studying something else). In that case, we divide the sample in block and randomly assign treatments to each sample (each block must have the same number of samples).

So we have (as `aov()` formula):
y ~ x + b

where
* y is the quantitative var
* x is the treatment
* b is the block

## What happens if you deviate from assumptions

#### Consequences of Non-Normality

* F-test is very robust against non-normal data
* Large sample size will approximate normality by Central Limit Theorem (size>50)
* unequal sample sizes between treatment groups magnify any departure from normality
* large deviation = decrease in power and efficiency

##### Remedial measures
* data transformation (CAUTION!!!)
* do not use the standard F-test

#### Consequences of non-independence
* Positively correlated data inflates standard error

##### Remedial measures
* proper study design
* If environmental factors -> block
* If auto-correlation -> transform the independent variable

#### Consequence of heterogeneous variances
* F-test is very robust against it
* t-test and contrasts are not! decrease in power and efficiency

o Eisenhart (1947) describes the problem of unequal variances as follows 
- the ANOVA model is based on the proportion of the mean squares of the factors and the residual mean squares   
- The residual mean square is the unbiased estimator of sigma^2, the variance of a single observation   
- The between treatment mean squares takes into account not only the differences between observations, sigma^2, just like the residual mean squares, but also the variance between treatments   
- If there was non-constant variance among treatments, we can replace the residual mean square with some overall variance, sigma^2, and a treatment variance, sigma_t^2, which is some weighted version of sigma_a^2 