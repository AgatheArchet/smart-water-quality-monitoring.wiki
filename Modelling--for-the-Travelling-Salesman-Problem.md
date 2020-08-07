# Wiki: Modelling for the Travelling Salesman Problem

To facilitate path planning, the problem modelling should take into account all constraints associated with the sailboat's properties, the wind's speed and direction as well as the measurement area's borders and obstacles.

#### Table of contents

[1. Design a simulation model for the sailboat](#1-design-a-simulation-model-for-the-sailboat)  
[2. Control the sailboat with waypoints](#2-control-the-sailboat-with-waypoints)  
[3. Represent the TSP with a graph](#3-represent-the-TSP-with-a-graph)  

#### Material needed

* Python 3.6
* Modules used: matplotlib, scipy, numpy, math

> You can use Python 2.7 but some characters may be not recognized by this version (Greek alphabet).

## 1. Design a simulation model for the sailboat

This section refers to the model proposed by J. Melin in chapter 2 of [_Modeling, control and state-estimation for an autonomous sailboat_](https://uu.diva-portal.org/smash/get/diva2:850625/FULLTEXT01.pdf). This assumes that: the boat has a unique effective sail and evolves in a 2D-space, where the influence of waves and current is neglected, and where the Coriolis and Centripetal forces are neglected (since velocity is assumed to be small).

### Variables of the boat

<p align="center"><img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/model/boat_variables.png" width="500" height="140"></p>

* The state vector of the boat is defined as :  

<p align="center"><img src="https://latex.codecogs.com/gif.latex?\small&space;\mathbf{x&space;}=&space;[x,y,&space;\theta,&space;v,&space;w&space;]^{T}" title="\small \mathbf{x }= [x,y, \theta, v, w ]^{T}" /></p>

with sailboat's position (<img src="https://latex.codecogs.com/gif.latex?\small&space;x,y" title="\small x,y" />), velocity <img src="https://latex.codecogs.com/gif.latex?\small&space;v" title="\small v" />, heading <img src="https://latex.codecogs.com/gif.latex?\small&space;\theta" title="\small \theta" />, and rotational speed, <img src="https://latex.codecogs.com/gif.latex?\small&space;\omega" title="\small \omega" /> given in a North-East-Up reference frame.

* δr is the angle of the rudder and δs is the angle of the sail which is proportional to the length of the mainsheet. 
* Others variables intrinsically linked to the boat's shape and dimensions:

|     | value | unit  | explaination             |
|-----|-------|-------|--------------------------|
| p1  | 0.03  | _     | drift coefficient        |
| p2  | 40    | kg/s  | tangential friction      |
| p3  | 6000  | kg.m  | angular friction         |
| p4  | 200   | kg/s  | sail lift                |
| p5  | 1500  | kg/s  | rudder lift              |
| p6  | 0.5   | m     | distance to sail CoE     |
| p7  | 0.5   | m     | distance to mast         |
| p8  | 2     | m     | distance to rudder       |
| p9  | 300   | kg    | mass of boat             |
| p10 | 400   | kg.m2 | moment of inertia        |
| p11 | 0.2   | _     | rudder break coefficient |

### Variables of the wind

<p align="center"><img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/model/winds.png" width="335" height="150"></p>

* True wind : <img src="https://latex.codecogs.com/gif.latex?\small&space;W_{tw}" title="\small W_{tw}" />, the coordinates in the global frame of the wind of speed <img src="https://latex.codecogs.com/gif.latex?\small&space;a" title="\small a" /> and direction <img src="https://latex.codecogs.com/gif.latex?\small&space;\psi" title="\small \psi" />. 
* Apparent wind : <img src="https://latex.codecogs.com/gif.latex?\small&space;W_{aw}" title="\small W_{c,aw}" />,  the (cartesian or polar) coordinates of the wind perceived by the boat in its frame (relative to its own direction).

<p align="center"><img src="https://latex.codecogs.com/gif.latex?\small&space;W_{p,tw}&space;=&space;[a_{tw},&space;\psi_{tw}]^{T}&space;\,&space;\,&space;\,&space;\,&space;\,&space;W_{c,aw}&space;=&space;\begin{bmatrix}&space;a_{tw}.cos(\psi_{tw}&space;-\theta)-v&space;\\&space;a_{tw}.sin(\psi_{tw}&space;-\theta)&space;\end{bmatrix}&space;\,&space;\,&space;\,&space;\,&space;\,&space;\&space;W_{p,aw}&space;=&space;\begin{bmatrix}&space;a_{aw}\\&space;\psi_{aw}&space;\end{bmatrix}" title="\small W_{p,tw} = [a_{tw}, \psi_{tw}]^{T} \, \, \, \, \, W_{c,aw} = \begin{bmatrix} a_{tw}.cos(\psi_{tw} -\theta)-v \\ a_{tw}.sin(\psi_{tw} -\theta) \end{bmatrix} \, \, \, \, \, \ W_{p,aw} = \begin{bmatrix} a_{aw}\\ \psi_{aw} \end{bmatrix}" />
<img src="https://latex.codecogs.com/gif.latex?\small&space;=&space;\begin{bmatrix}&space;\left&space;|W_{c,aw}\right&space;|\\&space;atan2(W_{c,aw})&space;\end{bmatrix}" title="\small = \begin{bmatrix} \left |W_{c,aw}\right |\\ atan2(W_{c,aw}) \end{bmatrix}" /></p>

### Evolution equations

Considering the sail force, the rudder force and the friction, we finally obtain (consult the paper for more detail):  

<p align="center"><img src="https://latex.codecogs.com/gif.latex?\small&space;\left\{\begin{matrix}&space;&&space;\dot{x}&space;&&space;=&space;&&space;v.cos(\theta)&space;&plus;&space;p1.a_{tw}.cos(\psi_{tw})\\&space;&&space;\dot{y}&space;&&space;=&space;&&space;v.sin(\theta)&space;&plus;&space;p1.a_{tw}.sin(\psi_{tw})\\&space;&&space;\dot{\theta}&space;&&space;=&space;&&space;\omega&space;\\&space;&&space;\dot{v}&&space;=&space;&\frac{g_{s}.sin(\delta_{s})-g_{r}.p_{11}.sin(\delta_{r})-p_{2}.v^{2}}{p_{9}}\\&space;&&space;\dot{\omega}&space;&&space;=&space;&\frac{g_{s}(p_{6}-p_{7}.cos(\delta_{s}))-g_{r}.p_{8}.cos(\delta_{r})-p_{3}.\omega&space;.v}{p_{10}}&space;\end{matrix}\right." title="\small \left\{\begin{matrix} & \dot{x} & = & v.cos(\theta) + p1.a_{tw}.cos(\psi_{tw})\\ & \dot{y} & = & v.sin(\theta) + p1.a_{tw}.sin(\psi_{tw})\\ & \dot{\theta} & = & \omega \\ & \dot{v}& = &\frac{g_{s}.sin(\delta_{s})-g_{r}.p_{11}.sin(\delta_{r})-p_{2}.v^{2}}{p_{9}}\\ & \dot{\omega} & = &\frac{g_{s}(p_{6}-p_{7}.cos(\delta_{s}))-g_{r}.p_{8}.cos(\delta_{r})-p_{3}.\omega .v}{p_{10}} \end{matrix}\right." /></p>

## 2. Control the sailboat with waypoints

This section refers to the strategy proposed by L. Jaulin and F. Le Bars in [_A simple controller for line following of sailboats_](https://www.ensta-bretagne.fr/jaulin/paper_jaulin_irsc12.pdf). 

> Talk about the variable used for control (general diagram).  How the boat controller works (main ideas). Problems linked with the integration method.

## 3. Represent the TSP with a graph

> Talk about the TSP problem. What must be taken into consideration (wind direction => asymmetrical). Explain why it cannot be solved by Dijsktra and Cristofield algorithms. 
> Explain the possible shape that the graph can take (Area class)
> Explain how the graph is created and how the vertices are added (Graph class).