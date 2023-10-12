Always try multiple methods to visualize data
### PCA (Principal Component Analysis)
[1] ordination technique which involves an eigenanalysis of the correlation matrix or the covariance matrix.

[2] multivariate procedure aimed at reducing the dimensionality of multivariate data while accounting for as much of the variation in the original ds as possible

#### ASSUMPTIONS
[2] assumes multivariate normality, but not very strictly. NOT IMPORTANT IF EXPLORATORY, BUT 

#### EIGENVALUE
[1] Let A be a p by p matrix and w a p-element vector.

[1] If it is true that Aw = l w for some scalar l , then w is an eigenvector of A and l is the corresponding eigenvalue.

[1] For a square matrix, there are as many eigenvectors and eigenvalues as there are rows and columns in the matrix.

[1] Eigenvalues have a meaning: variance explained (and sqrt(eigenvalues) is standard deviation).

#### TYPES
[1] If performed on a covariance matrix, the sum of the eigenvalues will equal the sum of the variances of all variables.

[1] If performed on a correlation matrix, the sum of the eigenvalues will equal the number of variables.

[1] In the latter case, data will be standardized to zero mean and unit variance (subtracting the mean and dividing by the sd)


[3] uses an orthogonal transformation to convert a set of observations of possibly correlated variables into a set of values of linearly uncorrelated variables

[4] find a small number of linear combinations of correlated parameters to describe most of the variation in the dataset with a small number of new uncorrelated parameters

[1] it takes your cloud of data points, and rotates it such that the maximum varaibility is visible.

[1] ANother way of saying this is that identifies your most important gradients

[1] PCA is a "rigid rotation" of the data matrix: it does not change the positions of points relative to each other; it just changes the coordinate systems.

[1] In PCA, axes are created such that the perpendicular distance from each object to the ordination axes is minimized.

[1] Thus, in some sense, the line is as close to all of the data as possible. Equivalently, the line goes through the maximum variation in the data.

##### IN R

[2] Two methods without missing values:
* eigen - `princomp` - spectral (or eigen) decomposition (R-mode examines cov and cor between variabs)
* svd   - `prcomp`  - singular value      decomposition (Q-mode examines cov and cor between samples) - PREFERRED

#### AXES
`axes == principal components == new variables`

`loading == weight == eigenvector`

[3] min(n-1,p) principal components, where n is number of observations and p is the number of variables

[1] linear combinations of variables.

[2] uncorrelated with each other

[2] ordered according to the amount of variation of the original variables they explain

[1] The first axis will, ideally, represent the dominant gradient, and will have the highest variance possible

[1] The second axis will be orthogonal to the first, and will explain some of the residual variation.

[1] The third will be orthogonal to the first and second components, and so on.

[1] How to determine how many axes are worth interpreting?
[1] We look at the eigenvalues, that represent the explained variance of the set.

[1] How do we know which variables contribute to which axes?
[1] We look at the "loadings"


#### PCA IS EXTREMELY USEFUL 
[1] when we expect species to be linearly (or even monotonically) related to each other

[2] when the variables within the data set are highly correlated 

[2] when there is a higher than normal ratio of explanatory variables to the number of observations


#### ISSUES
unimodal == very strongly curvilinear

species == variables

[1] PCA has a serious problem: the horseshoe effect.

[1] This is caused by the very strong curvilinearity of  variables distributions along gradients.

[1] Since variable response curves are typically very strongly curvilinear, horseshoe effects are common.


[Should one remove highly correlated variables before doing PCA?](https://stats.stackexchange.com/questions/50537/should-one-remove-highly-correlated-variables-before-doing-pca)

#### REFS
[[1]](http://ordination.okstate.edu/PCA.htm)
[[2]](http://web.archive.org/web/20160603053302/https://www.ime.usp.br/~pavan/pdf/MAE0330-PCA-R-2013)
[[3]](https://en.wikipedia.org/wiki/Principal_component_analysis)

### ordisurf

relates the unconstrained community ordination analysis to supplementary variables by fitting GAM-based smooth surfaces for continuous variables onto ordination using thin plate splines with cross-validatory selection of smoothness.



### nMDS (nonmetric MultiDimensionalScaling)
* nMDS use ranks distance and non-linear mapping
* unaffected by double zeros
* uses stress values as diagnostic (the lower, the better)
* If stress is bigger than 0.2, data are not well explained in 2D
* If the stressplot's fit line shoots right up at the maximum observed dissimilarity, you may need to turn on 'noshare' argumenti in metaMDS to trigger step across dissimilarities
* It is possible to get correlation of a species wit the axes of NMDS, but you shouldn't dot this for MDS since the orientation of axes is random and axes do not have a special meaning.

> m <- metaMDS(data);  cor(data, scores(m, dis="si"))

* the WA scores are expanded to have the same variance as the site scores (see argument expand in ?wascores). Argument shrink in scores.metaMDS method allows you to undo this expansion.

* you cannot  consider species as vectors, as that implies directionality or increasing abundance and there is no reason to assume that the abundance of a given taxon will increase linearly or even monotonically in a given direction across the nMDS plot. The species score computed as the weighted average of the site scores, is an optima (of nMDS site scores) and thus abundance declines as one moves away from the point. So in this  sense, you display the species scores in the same manner as on a CA or CCA plot, as a point, instead of the vector in PCA/RDA. However, the decline in CA is uniform in any direction (fitted not actual abundance), i.e. in 2-D the species score is the point at the top of a 2-D bell-shaped surface as this is the implied response model in CA. With nMDS there is no reason to assume this is the case.

### PCoA (Principal Coordinates Analysis)
* PCoA uses direct distances and linear mapping
* unaffected by double zeros
* Uses variance explained as diagnostic
* vegan:rda(x) base::prcomp(x) base::princomp(x) vegan::cmdscale(dist(x,method=euclidean)) metaMDS(x, dist="euclidean") all does the same exact thing! (rda, prcomp, cmdscale(dist...)) is inverted w/respect to (metaMDS and princomp)

Both nMDS and PCoA work with any type of distance (*for comparison, PCA uses Euclidean distance*), and nMDS is better than PCoA to show gradients in data;
PCoA is less computationally intensive than nMDS.

***

## Transformations

### Hellinger

The Hellinger transformation is defined as

<p align="center">
 <img src="http://latex.codecogs.com/png.latex?y%27%3D%5Csqrt%7B%5Cfrac%7By_%7Bij%7D%7D%7By_%7Bi.%7D%7D%7D">
</p>

where _j_ indexes the species, _i_ the site/sample, and _i._ is the row sum for the i_th_ sample (mind the dot)

It reduces the effect of species with high abundances and gives low weights to variables with low counts and many zeros. . If you have a large number of taxa applying the Hellinger transformation (or just the square root to already proportional abundance data) to be an improvement over and above just analyzing the % (or proportional) abundance data.
This could be useful if we are not interested in changes of absolute species abundances, but relative abundances. E.g. if species A has abundance 30 in sample 1 and 20 in sample 2, and species B has abundance 3 in sample 1 and 2 in sample 2, the absolute change is 10 for species A and 1 for species B, but relative change is the same for both. 

This transformation is dedicated to be used with euclidean distance

After Hellinger standardization (site profiles), joint absences (double zeros) are ignored in PCA and RDA since Hellinger distance is an asymmetric measure of resemblance (see Legendre and Gallagher 2001, Oecologia).

the "natural" distance choice for Hellinger trasformed data is Euclidean


***
## Distances


 ### bray curtis
  This measure treats differences between high and low variable values equally.
  BC distance will be non-zero if two communities differ insize, even if the relative abundance sis the same.
You either rarefy, or (in extremis) calculate distance from relative abundance (in this case BC is == to manhattan)

* variables with high abundance and few zeros contribute more to (dis)similarity measures e.g Hellinger


***
## RDA

The length of the first axis *in SD units) refers to the heterogeneity or homogeneity of the dataset, and can be used to decide wheter data should be analised by linear (<3SD) or unimodal (>4SD) ordination methods
is not that much sensitive to rare (unfrequent) species, contrary to CCA
dbRDA on Bray-Curtis dissimilarity matrix is an acceptable alternative to RDA on Hellinger-transformed data.

## CCA

CCA wants unimodal distribution
CCA wants standardized data
CCA is based on a double standardisation of sites and species and is known to give high weight to rare species: if you are not primarily interested by the indication of these speces, CCA is not interesting

Before doing a CCA, the heterogeneity in community composition must be tested with a DCA

## Mahalanobis distance

The Mahalanobis distance is a statistical measure used to calculate the distance between a point and a set of points in a multidimensional space, taking into account correlations between different variables. Its main assumptions include:

1. **Multivariate Normal Distribution**: The Mahalanobis distance assumes that the data follow a multivariate normal distribution, meaning that the variables involved are normally distributed in a multivariate context. 

2. **Independence of Variables**: Another key assumption is that the variables involved are independent or, at least, linearly independent.

3. **Constant Covariance**: The Mahalanobis distance assumes that variances and covariances between variables are constant across the entire variable space. 
4. **Random Samples**: Analysis using the Mahalanobis distance assumes that the data are random samples, meaning that the points in your dataset are randomly drawn and represent a larger population.

Mahalanobis distance is equivalent to the Euclidean distance on the PCA-transformed data (not just PCA-rotated!), where by "PCA-transformed" I mean (i) first rotated to become uncorrelated, and (ii) then scaled to become standardized. [ref](https://stats.stackexchange.com/questions/166525/is-mahalanobis-distance-equivalent-to-the-euclidean-one-on-the-pca-rotated-data)