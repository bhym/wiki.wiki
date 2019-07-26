# k-means

simple, yet often very effective unsupervised learning algorithm to find similarities in large amounts of data and cluster them accordingly. The k stands for the number of clusters which has to be set beforehand.
The guiding principles are:
* The distance between data points within clusters should be as small as possible.
* The distance of the centroids (= centre of the clusters) should be as big as possible.

It follows an iterative approach:
* Initialization: assign clusters randomly to all data points
* E-step (for expectation): assign each observation to the “nearest” (based on Euclidean distance) cluster
* M-step (for maximization): determine new centroids based on the mean of assigned objects
* Repeat steps 3 and 4 until no further changes occur
