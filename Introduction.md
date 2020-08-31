### Introduction

Flightmare is composed of two main components: a configurable rendering engine built on Unity and a flexible physics engine for dynamics simulation.
Those two components are totally decoupled and can run independently from each other. 
Flightmare comes with several desirable features: (i) a large multi-modal sensor suite, including an interface to extract the 3D point-cloud of the scene; (ii) an API for reinforcement learning which can simulate hundreds of quadrotors in parallel; and (iii) an integration with a virtual-reality headset for interaction with the simulated environment.

![flightmare](https://github.com/uzh-rpg/flightmare/blob/master/docs/flightmare.png)

### Software Components

* [flightlib](https://github.com/uzh-rpg/flightmare/tree/master/flightlib): Flightmare Library
  * Quadrotor Dynamics
  * Sensors Simulation
  * Unity Bridge
  * Python Wrapper
* [flightrender](https://github.com/uzh-rpg/flightmare/tree/master/flightrender): Flightmare Rendering Engine
  * Photo-realistic 3D Environment
  * RGB Images, Depth, Segmentation
* [flightrl](https://github.com/uzh-rpg/flightmare/tree/master/flightrl): Reinforcement Learning Algorithms and Examples
  * Deep Reinforcement Learning Algorithms, e.g., PPO
  * Reinforcement learning examples, e.g., quadrotor control 
* [flightros](https://github.com/uzh-rpg/flightmare/tree/master/flightros): ROS Wrapper for Flightmare Library
  * ROS wrapper 
  * Quadrotor Control example with PID controller, also simulate RGB Camera that can request images from Flightmare Rendering Engine.