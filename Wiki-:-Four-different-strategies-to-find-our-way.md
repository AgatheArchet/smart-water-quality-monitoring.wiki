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

After having declared the graph, chosen the wind's characteristics, and added the vertices, you have to decide how to define the edges. 
The *Graph* python class in the *graph.py* script of the *PathPlanning* folder already proposes three kinds of set up: 
* Manual Setup: to build all the edges on your own, or to modify one particular value (from its index or coordinates).
```python
# definition of the graph and the wind
x,y = [0,1,3,2.5,6,5,4],[0,1,6,1,0.5,4,1]
graph = Graph() 
graph.defineWind(angle=pi/2,speed=5)
graph.addVertices(x,y)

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

Although not very optimized, the use of randomness is a basic alternative to exact and costly algorithms that compare all possible path combinations. This algorithm provides good results for a large number of iterations.

* Description
```
Init: The first path is randomly generated. 

Actualization: Two random points of the path are exchanged to create a new path. 
               If this new path is shorter, we keep this path. 
               Otherwise, we keep the previous one.
```
* Implementation
```python
x,y = [0,1,3,2.5,6,5,4],[0,1,6,1,0.5,4,1]
graph = Graph() 
graph.defineWind(angle=pi/2,speed=5)
graph.addVertices(x,y)
graph.addEdgesAll()
graph.solveRandom(nb_of_tour=100000,show_evolution=True)
graph.plot() # graph before resolution
graph.plotPath(gradual=True) # graph with found path 
plt.figure(1)
plt.show()
```

## 3. The Loop strategy

This method is more exhaustive than the random strategy since all possible pairs of vertices are exchanged and tested. One iteration automatically tests all pairs of vertices once, so this method needs fewer iterations than the previous one.

* Description
```
Init: The first path is randomly generated. 

Actualization: For i in range(number_of_vertices):
                   For j in range(i) and j!=i :
                      Points i and j of the path are exchanged to create a new path. 
                      If this new path is shorter, we keep this path. 
                      Otherwise, we keep the previous one.
```
* Implementation
```python
x,y = [0,1,3,2.5,6,5,4],[0,1,6,1,0.5,4,1]
graph = Graph() 
graph.defineWind(angle=pi/2,speed=5)
graph.addVertices(x,y)
graph.addEdgesAll()
graph.solveLoop(nb_of_tour=100,show_evolution=True)
graph.plot() # graph before resolution
graph.plotPath(gradual=True) # graph with found path 
plt.figure(1)
plt.show()
```

## 5. The Nearest Neighbour strategy

The philosophy of this approach (greedy algorithm) is making the locally optimal choice at each stage. There is no guarantee to find the best optimal path, but at least a solution is proposed in a very reasonable number of steps.

* Description
```
Init: The first point of the path is the starting point of the graph. 

Actualization: The next point of the path will be the nearest neighbor of the previous point. 
```
* Implementation
```python
x,y = [0,1,3,2.5,6,5,4],[0,1,6,1,0.5,4,1]
graph = Graph() 
graph.defineWind(angle=pi/2,speed=5)
graph.addVertices(x,y)
graph.addEdgesAll()
graph.solveNearestNeighbour()
graph.plot() # graph before resolution
graph.plotPath(gradual=True) # graph with found path 
plt.figure(1)
plt.show()
```
## 4. The Genetic algorithm strategy

The last algorithm is inspired by Charles Darwin's theory of natural evolution. It reflects the process of natural selection where the fittest individuals are selected for reproduction in order to produce offspring of the next generation. Relevant results emerge with a minimal number of individuals and an high temperature.

* Description
```
Init: A population of individuals is created. Each individual is a randomly generated path.
      The initial fitness score of each individual is calculated.

Actualization: Crisis: Only the best 50% of individuals survived (based on fitness score). 
               Children are born (a surviving individual duplicates himself two or three times, like some bacterias, to keep the population constant).
               Mutations occur: two random points are exchanged in the path of each individual.
                 If the individual is fitter, he survives.
                 Otherwise, if an individual has not become fitter with mutations, its chances of surviving are of 0.987 (luck).
```
* Implementation
```python
x,y = [0,1,3,2.5,6,5,4],[0,1,6,1,0.5,4,1]
graph = Graph() 
graph.defineWind(angle=pi/2,speed=5)
graph.addVertices(x,y)
graph.addEdgesAll()
graph.solveGenetic(temperature = 1000000, pop_size = 20, show_evolution=True)
graph.plot() # graph before resolution
graph.plotPath(gradual=True) # graph with found path 
plt.figure(1)
plt.show()
```