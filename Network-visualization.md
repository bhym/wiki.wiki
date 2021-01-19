# Force-Directed layout algorithms

Force-directed methods define an objective function which maps each graph layout into a number in *R*+ representing the energy of the layout.
This function is defined in such a way that low energies correspond to layouts in which adjacent nodes are near some pre-specified distance from each other, and in which non-adjacent nodes are well-spaced. A layout for a graph is then calculated by finding a minimum of this objective function.

## [Kamada-Kawai Method](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.387.7401&rep=rep1&type=pdf)

Imagine that the n vertices in an on-screen graph are connected by _springs_. The graph becomes a dynamical system that tries to reach a minimum-energy  state, where springs are, as much as possible, not stretched or compressed overmuch from their ``relaxed-state length''. The cost function to be minimized is
<p align="center">
 <img src="https://latex.codecogs.com/png.latex?\bg_white\sum_{i=1}^{n-1}&space;\sum_{j=i&plus;1}^{n}&space;\frac{1}{2}k_{ij}(\left&space;\|&space;y_i&space;-&space;y_j&space;\right&space;\|&space;-&space;l_{ij})^{2},&space;\text{with&space;}&space;l_{ij}&space;=&space;L&space;d_{ij}&space;\text{&space;and&space;}&space;k_{ij}&space;=&space;\frac{K}{d^{2}_{ij}}" title="\text{Cost} = \sum_{i=1}^{n-1} \sum_{j=i+1}^{n} \frac{1}{2}k_{ij}(\left \| y_i - y_j \right \| - l_{ij})^{2}, \text{with } l_{ij} = L d_{ij} \text{ and } k_{ij} = \frac{K}{d^{2}_{ij}}">
<\p>

* remember that ||x - y|| is the euclidean norm between x and y
* minimum distance increase as the shortest path between i and j increase
* the magnitude increase as the shortest path between i and j increase