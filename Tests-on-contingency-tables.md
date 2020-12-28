The test statistic is approximately χ2 distributed.
According to Agresti in Categorical Data Analysis, Yates said Fisher recommended the hyper-geometric distribution for an exact test.
And Yates proposed this correction so the continuity corrected χ2 test approximates the result of the exact test.
But nowadays, any computer can perform Fisher's exact test.

So instead of using the correction, you might as well use the exact test. 
So there is no good reason to use the continuity correction nowadays. 
All of this usually only matters at small sample sizes. 
At large sample sizes, all the methods should be quite similar.

However, at small sample sizes, one is usually better off performing a mid-P test.
This is because Fisher's exact test is based on the hyper-geometric distribution.
This distribution is discrete, so at small sample sizes, it can only return a limited number of p-values.
And Fisher's exact test usually ends up being conservative.

Agresti recommends the mid-P test at small sample sizes.
For what it's worth, you know the sample size is small when the test you use matters.