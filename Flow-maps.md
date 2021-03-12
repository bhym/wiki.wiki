Spatial one-to-many flow (**SOTOMF**): 
A flow tree reaches out from an origin to multiple destinations. The tree connects the origin to all destinations, captures the destinations' spatial distribution pattern, and keeps edges from crossing.

# Triangulation, network, shortest path, and smooth algorithm ([**TNSS**](https://www.tandfonline.com/doi/full/10.1080/15230406.2018.1437359))
The proposed one-to-many flow layout algorithm is based on the Steiner tree. 
TNSS first adds a large set of candidate points and then strategically chooses a subset for the Steiner tree through a series of dynamic shortest-path finding procedures.
It triangulates the mapped space using the origin and destinations and automatically generated candidate extra points, from which a network is built.

# Steiner tree
A Steiner tree is a connected subgraph that connects a set of points with minimum total length using extra points that are not part of the original set.
The key to building a Steiner tree is to determine the extra points or intermediate nodes' number and locations.
The core of TNSS is to construct, simplify, smooth, and render an approximate Steiner tree.

# Main Procedure:
1. Add the origin, destinations, and extra points as potential intermediate nodes for the approximate Steiner tree; 
2. Triangulate all points, construct a network from the triangles, and conduct a series of stylized shortest network path analyses from the origin to destinations, which would build the approximate Steiner tree.
3. Refine the tree paths using simplification, repositioning, and smoothing;
4. Render the flow layout paths with varying colours and widths based on the flow volumes.

The algorithm first computes the shortest network paths from the origin to each destination. It then sorts them by network path lengths and flow volumes. All destinations must be sorted using a combination of the shortest-path length to the origin and the flow volume so that longer paths with higher volumes are prioritized.
