Always try multiple methods to visualize data

### ordisurf

relates the unconstrained community ordination analysis to supplementary variables by fitting GAM-based smooth surfaces for continuous variables onto ordination using thin plate splines with cross-validatory selection of smoothness.



### nMDS (nonmetric MultiDimensionalScaling)
* nMDS use ranks distance and non-linear mapping
* unaffected by double zeros
* uses stress values as diagnostic (the lower, the better)
* If stress is bigger than 0.2, data are not well explained in 2D
* If the stressplot's fit line shoots right up at the maximum observed dissimilarity, you may need to turn on 'noshare' argumenti in metaMDS to trigger step across dissimilarities
* It is possible to get correlation ofr a species wit the axes of NMDS, but you shouldn't dot this for MDS since there the orientation of axes ir random and axes do not have a special meaning.

> m <- metaMDS(data);  cor(data, scores(m, dis="si"))

* the WA scores are expanded to have the same variance as the site scores (see argument expand in ?wascores). Argument shrink in scores.metaMDS method allows you to undo this expansion.

* you cannot  consider species as vectors, as that implies directionality or increasing abundance and there is no reason to assume that the abundance of a given taxon> will increase linearly or even monotonically in a given direction across the nMDS plot. The species score computed as the > weighted average of the site scores, is an optima (of nMDS site scores) and thus abundance declines as one moves away from the point. So in this  sense, you display the species scores in the same manner as on a CA or CCA plot, as a point, instead of the vector in PCA/RDA. However, the
> decline in CA is uniform in any direction (fitted not actual abundance), i.e. in 2-D the species score is the point at the top of a 2-D bell-shaped surface as this is the implied response model in CA. With nMDS there is no reason to assume this is the case.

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
