# Wiki: Four different strategies to find our way

Now that the sailboat and the measurement zone are defined and modeled, various algorithms can be implemented to solve this specific Travelling Salesman Problem. To make the boat autonomous, various maps and measurement patterns will be used.

#### Table of contents

[1. How to define the edges?](#1-how-to-define-the-edges)  
[2. The Random strategy](#2-the-random-strategy)  
[3. The Loop strategy](#3-the-loop-strategy)  
[4. The Genetic algorithm strategy](#4-the-genetic-algorithm-strategy)  
[5. The Nearest Neighbour strategy](#5-the-nearest-neighbour-strategy)

#### Material needed

* Python 3.6
* Modules used: matplotlib, scipy, numpy, math

> You can use Python 2.7 but some characters may be not recognized by this version (Greek alphabet).

> This wiki assumes you have already read the [Modelling for the salesman problem](https://github.com/AgatheArchet/smart-water-quality-monitoring/wiki/Modelling--for-the-Travelling-Salesman-Problem) wiki section, especially the last part.

## 1. How to define the edges?

Some situations ask to define the edges in a particular way. The *Graph* python class already proposes three kinds of set up: 
* Manual Setup: to build all the edges on your own, or to modify one particular value.
```python
# the graph is already initialized with vertices, the wind is defined.
print(graph.vertices) # to know the indexes of the two vertices we want to link together.
graph.addEdge(from_node = index1, to_node = index2, weight = value, obstacle=False) # construct edge in one direction
print(graph.edges[(index1,index2)]) # returns the weight
print(graph.edges[(index2,index1)]) # does not work
```
```python
# the graph is already initialized with vertices, the wind is defined.
print(graph.vertices) # to know the available coordinates
graph.addEdgeFromCoords(from_node = (x1,y1), to_node = (x2,y2) , weight= value)
print(graph.edges[(index1,index2)]) # returns a first weight
print(graph.edges[(index2,index1)]) # returns a second weight
```
* Complete Setup: to connect all the vertices together, in order to create a complete graph. 

```python
# the graph is already initialized with vertices, the wind is defined.
graph.addEdgesAll()
print(graph.edges) # all the existing links with their associated weight
```

* Delaunay Setup: to connect the vertices with their closest neighbors, so that it automatically disqualifies long edges.

```python
# the graph is already initialized with vertices, the wind is defined.
graph.addEdgesDelaunay()
print(graph.edges) # all the existing links with their associated weight
```

> If the wind speed is superior to 0, the weighted graph.edges[(vertexA,vertexB)] and graph.edges[(vertexB,vertexA)] are not equal due to wind penality.

## 2. The Random strategy

> The first path is randomly generated. Two random points of the path are exchanged to create a new path. If this new path is shorter, we keep this path. Otherwise, we keep the previous one.

## 3. The Loop strategy

> The first path is randomly generated. From two loops range(i,n) and range (j,n), two points i and a point j are exchanged to create a new path. If this new path is shorter, we keep this path. Otherwise, we keep the previous one.

## 4. The Genetic algorithm strategy

## 5. The Nearest Neighbour strategy

> The first point is the starting point of the graph. The next point of the path will be the nearest neighbor of the previous point. This algorithm runs in one tour.
