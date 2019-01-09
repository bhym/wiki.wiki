# Basic concepts
* in networks, nodes are connected by edges.
* both nodes and edges may have more that one attribute
* weight and direction are two important edge attributes 
* nodes can be explicit and inferred
* a **dense** network is a network where everything is connected with everything
* a **sparse** network is a network where a big part of the nodes are connected to the remaining part
* how many nodes, how many edges, and which nodes have which edges will be the driving force of any network analysis
### Bimodal / Bipartite 
There are two types of nodes
### multimodal
There are more than two types of nodes

## Node properties
### Degree (a.k.a. centrality)
how many edges the node is connected to
* often networks have power-law properties, i.e. a small number o nodes have an exceptional high degree, whereas most nodes have very low degrees
### Neighbours
all nodes directly connected to a specific node
### Isolate 
a node wightout edges
### Strenght (Weighted networks)
the sum of weights of all the edges the node is connected to

## Very brief reminder of [Power laws](https://en.wikipedia.org/wiki/Power_law)

* power laws are of the form 

![equation](http://latex.codecogs.com/gif.latex?\alpha%20x^{\beta})
* they decay exponentially when beta is negative
* they are lines if plotted in log-log coordinates
* [Zipf's ](https://en.wikipedia.org/wiki/Zipf%27s_law), [Pareto's](https://en.wikipedia.org/wiki/Pareto_principle), and [Benford's](https://en.wikipedia.org/wiki/Benford%27s_law) all are power laws
