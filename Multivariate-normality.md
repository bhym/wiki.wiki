It is preferable to test it when preparing data for PCA.

```r
  mu  <- colMeans(X)                                                              
  sig <- cov(X)                                                                   
  stopifnot(mahalanobis(X, 0, diag(ncol(X))) == rowSums(X * X))                   
  D2 <- mahalanobis(X, mu, sig);                                                  
  n  <- dim(X)[1]                                                                 
  p  <- dim(X)[2]                                                                 
  par(mfrow = c(2, 1))
  plot(density(D2, bw = 5), main = paste("Mahalanobis Distances"), type="o")
  qqplot(qchisq(ppoints(n), df = p), D2,
         main = "Q-Q Plot of Mahalanibis DsSquared vs. Quantiles of Chi Squared")
  abline(0, 1, col = "gray")
```