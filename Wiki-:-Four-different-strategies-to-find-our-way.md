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

> This wiki assumes you have already read the [Modelling for the salesman problem](https://github.com/AgatheArchet/smart-water-quality-monitoring/wiki/Modelling--for-the-Travelling-Salesman-Problem) wiki section

## 1. How to define the edges?

Some situations ask to define the edges in a particular way. The *Graph* python class already proposes three kinds of set up: 
* Manual Setup: to build all the edges on your own, or to modify one particular value.

* Complete Setup: to connect all the vertices together, in order to create a complete graph. 

* Delaunay Setup: to connect the vertices with their closest neighbors, so that it automatically disqualify long edges.

## 2. The Random strategy

## 3. The Loop strategy

## 4. The Genetic algorithm strategy

## 5. The Nearest Neighbour strategy
