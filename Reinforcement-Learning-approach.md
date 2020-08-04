# Wiki: Reinforcement Learning approach

All paths calculated with previous algorithms offer solutions, but not necessarily the optimal ones. Further approaches such as Q-Learning and Deep Q-Learning algorithms could provide more interesting long-term strategies for the boat.

#### Table of contents

[1. Q-Learning principles](#1-q-learning-principles)  
[2. Reinforcement learning applied to an autonomous sailboat](#2-reinforcement-learning-applied-to-an-autonomous-sailboat)    

#### Material needed

* Python 3.6
* Modules used: matplotlib, scipy, numpy, math

> You can use Python 2.7 but some characters may be not recognized by this version (Greek alphabet).

## 1. Q-Learning principles

### The choice of Reinforcement Learning

Main Machine Learning algorithms can be divided into three main groups, depending on the task asked:

<p align="center"><img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/machine_learning/types.jpg" width="400" height="215"></p>

* Supervised Learning: task driven, for classification into groups and prediction of future values.
* Unsupervised Learning: data driven, for undirect identification of clusters or patterns.
* Reinforcement Learning: learn from mistakes and reward, to understand how to act in a given environment.

In path planning problems, evaluating a route with a score makes more sense (their length/obstacle collisions), the optimal path is not always known, and finding general rules for performing a good path, with directions alone, in an unknown environment seems complicated to implement. These reasons naturally lead to Reinforcement Learning.

For convenience, algorithms based on Q-Learning and Deep Q-Learning will be used.

### Q-Learning philosophy

<p align="center"><img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/machine_learning/q_step.png" width="362" height="139"></p>

Reinforcement learning involves an agent <img src="https://latex.codecogs.com/gif.latex?s" title="s" />, a set of states <img src="https://latex.codecogs.com/gif.latex?S" title="S" />, and a set <img src="https://latex.codecogs.com/gif.latex?A" title="A" /> of actions per state. By performing an action <img src="https://latex.codecogs.com/gif.latex?a&space;\in&space;A" title="a \in A" />, the agent transitions from state to state. Executing an action in a specific state provides the agent with a reward (a numerical score)._Q_ refers to the function that returns the reward used to provide the reinforcement and can be said to stand for the _quality_ of an action taken in a given state. 

For a finite Markov decision process (here, some possible positions), Q-learning finds an optimal policy in the sense of maximizing the expected value of the total reward over all successive steps, starting from the current state.

### Q-Learning algorithm

For classic Q-Learning, the Q-function evolution is represented with a Q-Table. Then, the main steps are :

<p align="center"><img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/machine_learning/q_update.png" width="400" height="225"></p>
parameted with:

* <img src="https://latex.codecogs.com/gif.latex?\varepsilon" title="\varepsilon" />, the random explorer (to avoid loops and encourage exploration)
* e the horizon (number of total trainings)

At each step, the Q-Table is updated according to this Bellman's equation:

<p align="center"><img src="https://github.com/AgatheArchet/smart-water-quality-monitoring/blob/master/pictures/machine_learning/bellman.png" width="537" height="94"></p>

where:
* <img src="https://latex.codecogs.com/gif.latex?\alpha" title="\alpha" /> is the learning rate (how is new score important compared to previous ones ?)
* <img src="https://latex.codecogs.com/gif.latex?\gamma" title="\gamma" /> is the discount factor (is the problem looking for instant or long-term rewarding ?)

The better these hyperparameters (<img src="https://latex.codecogs.com/gif.latex?\varepsilon" title="\varepsilon" />, e, <img src="https://latex.codecogs.com/gif.latex?\alpha" title="\alpha" />, <img src="https://latex.codecogs.com/gif.latex?\gamma" title="\gamma" />) are calibrated, the more efficient the algorithm. 

## 2. Reinforcement learning applied to an autonomous sailboat

This section is inspired by the strategy proposed by A. Junior, D. Henrique dos Santos, A. Fernandes de Negreiros, J. Boas de Souza Silva and L. Gonçalves in  [High-Level Path Planning for an Autonomous Sailboat Robot Using Q-Learning](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7146235/pdf/sensors-20-01550.pdf)
