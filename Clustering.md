# k-means
follows an iterative approach:
* Initialization: assign clusters randomly to all data points
* E-step (for expectation): assign each observation to the “nearest” (based on Euclidean distance) cluster
* M-step (for maximization): determine new centroids based on the mean of assigned objects
* Repeat steps 3 and 4 until no further changes occur
