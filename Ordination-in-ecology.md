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

Both nMDS and PCoA work with any type of distance (*for comparison, PCA uses Euclidean distance*), and nMDS is better than PCoA to show gradients in data