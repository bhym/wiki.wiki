# PERMuational ANalysis Of VAriance

difference in taxa in site between years and between ponds. Are these independent replications? Notes that you have
* _Temporal auto-correlation_ species composition during the last sample period is dependent on what was there previously
* _Spatial auto-correlation_ species composition in nearby communities are dependent on species composition in communities near them


"Recall that for traditional one-way ANOVA, the assumptions are 
* errors are independent, 
* errors are  normally distributed with a mean of zero and a common variance
* treatment effects are additive. 

In the case of a one-way analysis, the PERMANOVA test using permutations assumes
*  that the observation units are exchangeable under a true null hypothesis. 
 * implicit in the notion of exchangeability is the notion of independence, for if observations are correlated with one another (e.g., temporally or spatially), then randomly shuffling them will destroy this kind of inherent structure, if it is there. Thus, in general, we would assume that the observation units are independent of one another. 
* In contrast, we do not at all expect the individual variables which have been measured on the same observation units (in the multivariate case) to be independent of one another, and this is not assumed. "