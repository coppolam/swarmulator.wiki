With Swarmulator it is easy to use your own controller.

All controllers must be a child of the class `Controller`, to be found at `sw/simulation/controller.cpp`. 
You can define a controller as a child class of `Controller`, and then define that you want to use it in `sw/settings.h`.
You can look at the controllers in `sw/simulation/controllers/...` for examples.
You can use the functions in `OmniscientObserver` in order to simulate the sensing of other agents as you see fit.