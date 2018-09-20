Swarmulator is designed to handle independent threads for each different functions.

The main program launches 3 threads: _simulation, animation, log_.

![Alt text](https://g.gravizo.com/svg?%20%20digraph%20G%20%7B%0A%20%20%20%20aize%20%3D%224%2C4%22%3B%0A%20%20%20%20main%20%5Bshape%3Dbox%5D%3B%0A%20%20%20%20main%20-%3E%20simulation%3B%0A%20%20%20%20main%20-%3E%20animation%20%5Bstyle%3Ddotted%5D%3B%0A%20%20%20%20main%20-%3E%20logger%20%5Bstyle%3Ddotted%5D%3B%0A%20%20%7D)

Simulation runs by default. The animation and the logger can be made to not run, which can be useful when running tests that do not need to be logged, or when running many tests where seeing the animation is not important.

Activation and deactivation of animation and log can be done from `settings.h`