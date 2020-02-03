Always try multiple methods to visualize data


### nMDS (nonmetric MultiDimensionalScaling)
* nMDS use ranks distance and non-linear mapping
* unaffected by double zeros
* uses stress values as diagnostic (the lower, the better)
* If stress is bigger than 0.2, data are not well explained in 2D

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

***
## Distances


 ### bray curtis
  This measure treats differences between high and low variable values equally.

* variables with high abundance and few zeros contribute more to (dis)similarity measures
  e.g Hellinger

***
## RDA

The length of the first axis *in SD units) refers to the heterogeneity or homogeneity of the dataset, and can be used to decide wheter data should be analised by linear (<3SD) or unimodal (>4SD) ordination methods

## CCA

CCA wants unimodal distribution
CCA wants standardized data

Before doing a CCA, the heterogeneity in community composition must be tested with a DCA
