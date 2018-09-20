Swarmulator is designed to handle independent threads for each different functions.

The main program launches 3 threads: _simulation, animation, logger_.
* Simulation handles the global clock and spawns the agents. Each agent is also a separate detached thread.
* Animation handles the OpenGL animation and user interaction.
* Logger handles the logging of the states to a txt file, which is stored in `logs\log_<date+time>.txt

![Alt text](https://g.gravizo.com/svg?%20digraph%20G%20%7B%0A%20%20%20main%20-%3E%20simulation%3B%0A%20%20%20main%20-%3E%20animation%20%5Bstyle%3Ddotted%5D%3B%0A%20%20%20main%20-%3E%20logger%20%5Bstyle%3Ddotted%5D%3B%0A%20%20%20simulation%20-%3E%20Agent0%3B%0Asimulation%20-%3E%20Agent1%3B%0Asimulation%20-%3E%20Agent2%3B%0Asimulation%20-%3E%20AgentN%0A%20%7D)

The animation and the logger can be made to not run, which can be useful when running tests that do not need to be logged, or when running many tests where seeing the animation is not important.

Activation and deactivation of animation and log can be done from `settings.h`