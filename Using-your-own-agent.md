All agents must be a child of the class `Agent`, to be found at `sw/simulation/agent.cpp`. 
You can define an agent as a child class of `Agent`, and, as for controllers, define that you want to use it in `sw/settings.h`.
You can look at the controllers in `sw/simulation/agents/...` for examples of agents, where you can declare the dynamics of the agents.

![Alt text](https://g.gravizo.com/svg?digraph%20G%20%7B%0A%20%20Agent%20-%3E%20Particle%20%5Bdir%3Dback%5D%0A%20%20Agent%20-%3E%20Wheeled%20%5Bdir%3Dback%5D%0A%20%20Agent%20-%3E%20your_own_agent%20%5Bdir%3Dback%5D%0A%7D)