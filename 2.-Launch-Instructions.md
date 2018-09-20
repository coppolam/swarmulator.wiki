Swarmulator can be launched from the terminal. To run Swarmulator, use the following command: 

    .\swarmulator <nagents>

Where <nagents> is the number of agents you would like to have at the start of the simulation.
For example, if you want to start with 3 agents.

    .\swarmulator 3

The agents will start in random initial positions about the (0,0) point.
By default, the random positions are dictated by a uniform distribution with 0 mean and 0.5 standard deviation. This may be changed in the code in `simulation_thread.h`