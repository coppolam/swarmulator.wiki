With Swarmulator it is easy to use your own controller.

![Alt text](https://g.gravizo.com/svg?digraph%20G%20%7B%0A%20%20Controller%20-%3E%20Controller_Cartesian%20%5Bdir%3Dback%5D%0A%20%20Controller%20-%3E%20Controller_Bearing_Shape%20%5Bdir%3Dback%5D%0A%20%20Controller%20-%3E%20Controller_Lattice%20%5Bdir%3Dback%5D%0A%20%20Controller%20-%3E%20your_own_controller%20%5Bdir%3Dback%5D%0A%7D)

All controllers must be a child of the class `Controller`, to be found at `sw/simulation/controller.cpp`. 
You can define a controller as a child class of `Controller`, and then define that you want to use it in `sw/settings.h`.
You can look at the controllers in `sw/simulation/controllers/...` for examples.
You can use the functions in `OmniscientObserver` in order to simulate the sensing of other agents as you see fit.