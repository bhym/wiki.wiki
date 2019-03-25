# Basic concepts
* in networks, nodes are connected by edges.
* both nodes and edges may have more that one attribute
* weight and direction are two important edge attributes 
* nodes can be explicit and inferred
* a **dense** network is a network where everything is connected with everything
* a **sparse** network is a network where a big part of the nodes are connected to the remaining part
* how many nodes, how many edges, and which nodes have which edges will be the driving force of any network analysis
* **Laplacian Matrix** the matrix representation of the graph
### Bimodal / Bipartite 
There are two types of nodes
### Multi-modal
There are more than two types of nodes

## Node properties
### Degree (a.k.a. centrality)
how many edges the node is connected to
* often networks have power-law properties, i.e. a small number o nodes have an exceptional high degree, whereas most nodes have very low degrees
### Neighbors
all nodes directly connected to a specific node
### Isolate 
a node without edges
### Strength (Weighted networks)
the sum of weights of all the edges the node is connected to

## Very brief reminder of [Power laws](https://en.wikipedia.org/wiki/Power_law)

* power laws are of the form 

![equation](http://latex.codecogs.com/gif.latex?\alpha%20x^{\beta})
* they decay exponentially when beta is negative
* they are lines if plotted in log-log coordinates
* [Zipf's ](https://en.wikipedia.org/wiki/Zipf%27s_law), [Pareto's](https://en.wikipedia.org/wiki/Pareto_principle), and [Benford's](https://en.wikipedia.org/wiki/Benford%27s_law) all are power laws

# Network properties

## Small-worldness
A network is said to be small-world if most of its nodes are not neighbors of one another, but the neighbors of any of them are likely to be neighbors of each other and most nodes can be reached from every other node by a small number of hops or steps. 

## Scale-freeness
A network is said to be scale-free if the fraction p(k) of nodes with k connections with other nodes decreases polinomially with k, that is ![equation](http://latex.codecogs.com/gif.latex?p(k)\sim%20k-\gamma%2c\gamma>0). In other words, the degree's distribution follows a power law, which means that the fraction of nodes with huge number of edges is not negligible. [Scale-free networks are ultra-small worlds](http://havlin.biu.ac.il/Publications.php?keyword=Scale-free+networks+are+ultrasmall++&year=*&match=all)

## Clusters
A graph cluster is a sub-graph whose internal edge density is higher than external edge density

### Clustering Methods
Clustering a graph is known to be an hard problem. Theoretically, it could be solved computing
* the eigen-decomposition of the Laplacian Matrix.
```
g = graph_from_adjacency_matrix(A,mode = 'undirected')
#Graph Laplacian computation
degrees = apply(A, 1,sum)
L = diag(degrees)-A
#Spectral clustering : 5 lines of code
eigvalues = eigen(L)$values#SVD decomposition
eigV =eigen(L)$vectors#Keep eigenvectors
eigV = eigV [,300:1]#re-ordering of the eigenvectors
U = eigV[,1:10]#Projection
kmeans(U,4)#Clustering
```

However, this approach is computationally intractable for large networks. Modularity optimization (i.e. maximization of the modularity index) has thus been introduced, but being this a NP-hard problem , approximated solution based on greedy search are used. Random movement of nodes among community is used to prevent the algorithm to remain stuck in a local optimum. An example of greedy search for optimum modularity is impemented in the [Louvain](:10.1088/1742-5468/2008/10/P10008) algorithm. THis algorithm iterates two phases:

1. _optimization_, during which each node moves to one of its neighbors' clusters. in order to maximize the modularity index;
2. _aggregation_, during which each cluster is contracted to one node and edges weights are summed;

These two phases are iterated several times until a stop criterion.

# Graph models

## Preferential Attachment Model

In a PAM, a graph with N nodes is denoted as PA(N) and is defined recursively as follows: PA(2) is the unique tree with two nodes and PA(N) is given from PA(N-1) by adding a new node j and an edge (j,u) with probability p*u) proportional to the degree of u. Then, a new node has high probability to connect to a node with high degree.

# Code snips
#Community significance comparison
```
community.significance.test <- function(graph, vs, ...) {
    if (is.directed(graph)) stop("This method requires an undirected graph")
    subgraph <- induced.subgraph(graph, vs)
    in.degrees <- degree(subgraph)
    out.degrees <- degree(graph, vs) - in.degrees
    return(wilcox.test(in.degrees, out.degrees, ...)$p.value)
}
result=c()
for (i in 1:length(louv)){
	vs = (membership(louv)==i)
	result = c(result,community.significance.test(g,vs))
}
```