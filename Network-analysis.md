# Basic concepts
* in graphs, nodes are connected by edges.
* directional and weighted graphs are called networks
* both nodes and edges may have more that one attribute
* weight and direction are two important edge attributes 
* nodes can be explicit and inferred
* how many nodes, how many edges, and which nodes have which edges will be the driving force of any graph analysis

# More concepts
* a **dense** graph is a graph where everything is connected with everything
* a **sparse** graph is a graph where a big part of the nodes are connected to the remaining portion
* a **Laplacian Matrix** is the matrix representation of the graph

![](https://www.frontiersin.org/files/Articles/446469/fenvs-07-00059-HTML/image_m/fenvs-07-00059-t001.jpg)
(_from [this paper](https://www.frontiersin.org/articles/10.3389/fenvs.2019.00059/full)_)

## Node properties
### Dead leaf
node with in-degree equals to zero and out-degree different from zero
* removing dead leaves from a graphs is called ``pruning''
### Degree 
#### Centrality
the most connected node
* _how many edges the node is connected to_
#### Closeness
who can propagate information quickest
* _inverse of the sum of the path lengths from a note to each other note_
#### Betweenness 
who is most important in maintaining connection throughout the network
* _number of times a node is on the shortest pat between any other pair of nodes._
### Neighbors
all nodes directly connected to a specific node
### Isolate 
a node without edges
### Strength (Weighted graphs)
the sum of weights of all the edges the node is connected to


# Graph properties

A network is said to be
* **stable**  if it is without dead leaves
* **bimodal** (or **bipartite**) if it has two types of nodes
* **multi-modal** if it has more than two types of nodes

* often graph have power-law properties, (see Scale-freeness)

## Small-worldness
A graph is said to be small-world if most of its nodes are not neighbours of one another, but the neighbours of any of them are likely to be neighbours of each other, and most nodes can be reached from every other node by a small number of hops or steps. 

## Scale-freeness
A graph is said to be scale-free if the fraction p(k) of nodes with k connections with other nodes decreases polynomially with k, that is ![equation](http://latex.codecogs.com/png.latex?\bg_white;p(k)\sim%20k-\gamma%2c\gamma>0). In other words, the degree's distribution follows a power law, which means that the fraction of nodes with a huge number of edges is not negligible. [Scale-free graphs are ultra-small worlds](http://havlin.biu.ac.il/Publications.php?keyword=Scale-free+networks+are+ultrasmall++&year=*&match=all)

## Irreducible graphs
A graph is said to be **irreducible** if for any node _i_ we can reach any other node _j_ through a path of oriented links such that the link weight is positive.

## Nested architecture
A graph where nodes with few links tend to interact with a proper subset of the many links of any node with many links (in ecological terms, specialist species, with only a few mutualistic links, tend to interact with a proper subset of the many mutualistic partners of any of the generalist species.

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

However, this approach is computationally intractable for large graphs. Modularity optimization (i.e. maximization of the modularity index) has thus been introduced, but being this an NP-hard problem, approximated solutions based on greedy search are used. The random movement of nodes among the community is used to prevent the algorithm from remaining stuck in a local optimum. An example of a greedy search for optimum modularity is implemented in the [Louvain](:10.1088/1742-5468/2008/10/P10008) algorithm. This algorithm iterates two phases:

1. _optimization_, during which each node moves to one of its neighbours' clusters, to maximize the modularity index;
2. _aggregation_, during which each cluster is contracted to one node and edges weights are summed;

These two phases are iterated several times until a stop criterion.

# Graph models

## Preferential Attachment Model

In a PAM, a graph with N nodes is denoted as PA(N) and is recursively defined   as follows: PA(2) is the unique tree with two nodes, and PA(N) is given from PA(N-1) by adding a new node j and an edge (j,u) with probability p*u) proportional to the degree of u. Then, a new node has a high probability of connecting to a node with a high degree.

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

# Network Spandrel 
Any network property that emerges as a by-product of how species join the community and not as a result of selective forces that determine survival and abundance.
Non-random patterns may be associated to spandrels (e.g. during to the community assembly process) or to selection.Random patterns may also be associated to spandrels (e.g. immigration).  