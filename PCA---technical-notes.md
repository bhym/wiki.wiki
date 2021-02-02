Ref: [[2]](hhttp://web.archive.org/web/20160603053302/https://www.ime.usp.br/~pavan/pdf/MAE0330-PCA-R-2013)

### SPECTRAL DECOMPOSITION
```r  
  princomp(
    formula
    data #data frame containing the variables
    subset #an optional vector used to select particular rows
    na.action 
    x #matrix or data frame to be used
    cor #logical, true work on cor, else cov
    scores #logical, if you want or not want scores
    covmat # alternative covariance matrix
    newdata #ptopnal dataset to predict into
    )
    output list x(
    sdev     # sds of the principal components (i.e. sqrt of the eigenvalues)
    loadings # eigenvector matrix
    center   # column means of the original data used to center each variable)
    scale    # original sd of each column used to scale each variable
    n.obs    # the number of observations
    scores   # the new variables
    call     # the call used to perform the analysis

```
#### manual spectral decomposition and parameter calculation
* _ on scaled data/cor_
* _equivalent to_ `princomp(X, cor=T)`
```r  
    X2 <- scale(X)  #New scaled dataset with mean 0 and sd 1                        
    e_cor <- eigen(cor(X))                                                          
    eigenvalues <- e_cor$values                                                     
    eigenvectors <- e_cor$vectors                                                   
    sdev <- sqrt(eigenvalues)  #Std of the new components                           
    scores <- X2 %*% eigenvectors  #New variables                                   
    total_var <- sum(diag(cov(X2)))  #Calculate total variance in scaled data       
    # Calculate proportion of varaince explained and cumulative variance explained   
    prop_var <- cum_var <- rep(NA, ncol(X))  #Create empty vectors                  
    for (i in 1:ncol(X)) {                                                           
        prop_var[i] <- var(scores[, 1]) / total_var                                  
    }                                                                                
    for (i in 1:ncol(X)) {                                                           
        cum_var[i] <- sum(prop_var[1:i])                                             
    }                                                                                
```


### SINGULAR VALUE DECOMPOSITION AND PARAMETER CALCULATION
```r  
prcomp(
    formula
    data #data frame containing the variables
    subset #an optional vector used to select particular rows
    na.action 
    retx #logical, true return rotated variables
    center #logical, true if you want to center on zero)
    scale #logical, true if you want to scale)
    tol #components whose magnitude is below the provided value will be omitted
    newdata #ptopnal dataset to predict into
  )
    output list x (
    sdev     # sds of the principal components (i.e. sqrt of the eigenvalues)
    rotation # eigenvector matrix
    x        # the new variables
    center   # column means of the original data used to center each variable)
    scale    # original sd of each column used to scale each variable
    )
```
  #### manual svd
    X2 <- scale(X)
    scale.svd <- svd(X2, nu = 0) #nu=0 tell R to not compute any left singular vector
    #outputs the eigenvectors (v) and the singular values of the data (d)
    var <- nrow(X) - 1 #Calculate the divisor for the variance
    sdev <- scale.svd$d/sqrt(var) #Calculate standard eviation of new variables
    eigenvalues <- sdev * sdev
    eigenvectors <- scale.svd$v
    scores <- X2 %*% eigenvectors #Calculate the new components
    total.var <- sum(diag(cov(X2))) #Calculate total variance in scaled data
    # Calculate proportion of varaince explained and cumulative variance explained   
    prop_var <- cum_var <- rep(NA, ncol(X))  #Create empty vectors                  
    for (i in 1:ncol(X)) {                                                           
        prop_var[i] <- var(scores[, 1]) / total_var                                  
    }                                                                                
    for (i in 1:ncol(X)) {                                                           
        cum_var[i] <- sum(prop_var[1:i])                                             
    }                                                                                
``` 
