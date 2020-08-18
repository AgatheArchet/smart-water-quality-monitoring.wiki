# Wiki : Integration of borders and obstacles into the map

The majority of coastal areas have irregular borders and obstacles. Then, the autonomous boat must integrate obstacle avoidance strategies when planning its path.

#### Table of contents

[1. Avoid obstacles with short detours](#1-avoid-obstacles-with-short-detours)  
[2. Exploit Voronoi diagram against too many obstacles](#2-exploit-voronoi-diagram-against-too-many-obstacles)

#### Material needed

* Python 3.6
* Modules used: matplotlib, scipy, numpy, math

> You can use Python 2.7 but some characters may be not recognized by this version (Greek alphabet).

## 1. Avoid obstacles with short detours



## 2. Exploit Voronoi diagram against too many obstacles

In another scenario, where the boat needs to go through a zone with multiple obstacles but does not need to make measurements, Voronoi diagram is a common tool for avoiding obstacles.

* Steps of the algorithms

0. The coordinates of the edges of the obstacles as well as the frame of the zone are the points used to obtain the Voronoi diagram. Concave obstacles are transformed into convex polygons for convenience.

<p align="center"><img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/TSP/Voronoi_step_0.png" width="300" height="150">
<img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/TSP/Voronoi_step_1.png" width="300" height="150">
</p>

1. The Voronoi diagram is generated. Edges passing trough obstacles or inside them are identified and removed.

<p align="center">
<img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/TSP/Voronoi_step_2.png" width="300" height="150">
<img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/TSP/Voronoi_step_3.png" width="300" height="150">
</p>

2. Finally, Dijkstra's algorithm is used to join another point using the shortest path.

<p align="center">
<img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/TSP/Voronoi_step_4.png" width="300" height="150">
<img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/TSP/Voronoi_step_5.png" width="300" height="150">
</p>
 