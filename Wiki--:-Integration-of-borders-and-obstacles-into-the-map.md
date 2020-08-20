# Wiki : Integration of borders and obstacles into the map

The majority of coastal areas have irregular borders and obstacles. Then, the autonomous boat must integrate obstacle avoidance strategies when planning its path.

#### Table of contents

[1. Avoid obstacles with short detours](#1-avoid-obstacles-with-short-detours)  
[2. Exploit Voronoi diagram against too many obstacles](#2-exploit-voronoi-diagram-against-too-many-obstacles)

#### Material needed

* Python 3.6
* Modules used: matplotlib, scipy, numpy, math

> This wiki assumes you have already read the [Four strategies to find our way](https://github.com/AgatheArchet/smart-water-quality-monitoring/wiki/Wiki-:-Four-different-strategies-to-find-our-way) wiki section.

> You can use Python 2.7 but some characters may be not recognized by this version (Greek alphabet).

## 1. Avoid obstacles with short detours

To make sure the boat will avoid obstacles without modifying its general trajectory, obstacles can be circumvented with safety distance as presented in [Optimization Based Motion Planning With Obstacles And Priorities](https://portal.research.lu.se/portal/en/publications/optimization-based-motion-planning-with-obstacles-and-priorities(b12d27fd-e3ca-4b72-bbbe-3dc93a3b6cdc).html) by Greiff and Robertsson.

* Steps of the algorithm

0. Polygon obstacles are inflated accordingly to a safety distance. Edges intersecting this new polygon are removed.

<p align="center">
<img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/avoidance/step_0.png" width="320" height="240">
<img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/avoidance/step_1.png" width="320" height="240">
<img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/avoidance/step_2.png" width="320" height="240">
</p>

1. All pairs of points with no edges linking them anymore are identified.

<p align="center">
<img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/avoidance/step_3.png" width="320" height="240"></p>

2. For each pair of points (A,B), summits of the safety polygon that are directly accessible from them are kept as new trajectory candidates. With projection (consult the paper for more details), the more insightful ones are selected.

<p align="center">
<img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/avoidance/step_5.png" width="320" height="240">
<img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/avoidance/step_5_2.png" width="320" height="240"></p>

3. Finally, the candidates allowing the shortest detour are selected, the newly formed path is added to the graph. 

<p align="center">
<img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/avoidance/step_5_3.png" width="320" height="240">
<img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/avoidance/step_6.png" width="320" height="240">
<img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/avoidance/step_7.png" width="320" height="240"></p>

* Implementation

0. Open the *graph.py* script in the PathPlanning folder of the GitHub project.
1. Copy-paste the following code:

```python
# measurement points
x,y = [0,1,3,2.5,6,5,4],[0,1,6,1,0.5,4,1]
# graph
G = Graph()
G.defineWind(angle=pi/2,speed=5)
G.addVertices(x,y)

# uncomment the edges building method
#G.addEdgesAll()
G.addEdgesDelaunay()

# obstacles
obx,oby = [3,3.25,3.5,3.5,3],[0.5,0,0.5,2,2]
G.addPolygoneObstacleAtCoords(obx,oby,safety_distance = 0.2)
#obx2,oby2 = [2.5,7.5,7.5,5,2.5],[0,0,15,17,15]
#G.addPolygoneObstacleAtCoords(obx2,oby2,safety_distance = 0.2)
    
# uncomment the solving strategy
G.solveRandom(100000,show_evolution=True)
# G.solveLoop(100,show_evolution=True)
# G.solveNearestNeighbour()
# G.solveGenetic(temperature = 1000000, pop_size = 20, show_evolution=True)
    
# plotting 
G.plot()
G.plotPath(gradual=True,obstacle_x = obx, obstacle_y = oby)
plt.figure(1)
plt.show()
```

You can add as many obstacles as long as the coordinates of their contours are positive.

## 2. Exploit Voronoi diagram against too many obstacles

In another scenario, where the boat needs to go through a zone with multiple obstacles but does not need to make measurements, Voronoi diagram is a common tool for avoiding obstacles.

* Steps of the algorithm

0. The coordinates of the edges of the obstacles as well as the frame of the zone are the points used to obtain the Voronoi diagram. Concave obstacles are transformed into convex polygons for convenience.

<p align="center"><img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/avoidance/Voronoi_step_0.png" width="300" height="150">
<img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/avoidance/Voronoi_step_1.png" width="300" height="150">
</p>

1. The Voronoi diagram is generated. Edges passing trough obstacles or inside them are identified and removed.

<p align="center">
<img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/avoidance/Voronoi_step_2.png" width="300" height="150">
<img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/avoidance/Voronoi_step_3.png" width="300" height="150">
</p>

2. Finally, Dijkstra's algorithm is used to join another point using the shortest path.

<p align="center">
<img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/avoidance/Voronoi_step_4.png" width="300" height="150">
<img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/avoidance/Voronoi_step_5.png" width="300" height="150">
</p>
 
* Implementation

0. Open the *voronoi.py* python script in the folder PathPlanning of the GitHub project. Be sure to have in the same environment the *boat.py* script. 
1. In the 'name'=='main' section, precise the area's dimension and the list of obstacle
2. Then precise the starting and ending points (defined by their index in the G.vertices dictionary)