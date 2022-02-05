http://www.ncbi.nlm.nih.gov/pubmed/?term=24487276

## taken from [here](http://epilepsygenetics.net/2015/07/15/here-is-why-cadd-has-become-the-preferred-variant-annotation-tool/)

CADD? You can think about CADD as a “meta-annotation” tool that uses information from many functional annotation tools.. 

use a support vector machine (SVM);  Kircher and collaborators used existing genomic variation compared to simulated genomic variation.

The concept behind their training set was to compare genetic variation that is tolerated in the human species from simulated data. This simulated data should represent possible de novo mutations in human that may have occurred, but that were not fixed in the human population, possibly because they are disease-causing. 

Define two groups: variation known and tolerated vs variation never known (assuming not known is disease-causing)
Generate annotation with many (60) tools
Generate scores to compensate gaps in individual annotation tools
Train algorithm with score
Generate every possible scores for virtually every possible genomic variant.

Usually, a scaled CADD score of 20 means that a variant is amongst the top 1% of deleterious variants in the human genome.
A scaled CADD score of 30 means that the variant is in the top 0.1% and so forth. 
CADD has basically helped sort causative mutations from non-causative mutations.
CADD outperforms many of the other annotation tools.