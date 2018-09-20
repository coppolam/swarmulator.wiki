Swarmulator uses a configuration file called `parameters.xml` in order to load run-time parameters. These are loaded when Swarmulator starts.

`parameters.xml` is to be found in in the `conf` folder.

Here you can edit all the run-time parameters. These are described below:

* `simulation_updatefreq`: Refresh-rate of the simulation.
* `simulation_realtimefactor`: Simulation real-time factor.

* `window_width`: Height of the animation window (in pixels)
* `window_height`: Width of the animation window (in pixels)
* `scale`: Scale of the Agents drawn
* `mouse_drag_speed`: Sensitivity of the mouse during drag-and-drop actions. Use 1.0 for a 1 to 1 feel.
* `mouse_zoom_speed`: Sensitivity of zoom function to motion of the scroll wheel.
* `animation_updatefreq`: Frame-rate of the animation.

* `logger_updatefreq`: Log-rate. If the logger thread is activated, then this will create a text log at the indicated rate (with respect to the simulation time).
 