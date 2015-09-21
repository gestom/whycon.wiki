# WhyCon Manual

## How does it work?

The base of the localization system is an efficient circular marker (ring or roundel) detector.
This efficiency allows for detection of hundred of markers above camera frame-rate.
The black-and white markers can be easily printed. A single marker allows for obtaining 5DoF (3D position + 2 angles).
When constrained to planar, ground motions, the precision can be further improved.

For more in-depth description of the algorithm, please look at the following publications:

> “A Practical Multirobot Localization System” , T. Krajník, M. Nitsche, J. Faigl, P. Vaněk, M. Saska, L. Přeučil, T. Duckett, and M. Mejail, ,” Journal of Intelligent & Robotic Systems, 2014.
>
> “External localization system for mobile robotics” , T. Krajnik, M. Nitsche, J. Faigl, T. Duckett, M. Mejail, and L. Preucil, ,” in Advanced Robotics (ICAR), 2013 16th International Conference on, 2013

## Technical Details

If you are interested on how this the algorithms are implemented, continue [here](Implementation). Note that several improvements were made with respect to the previously published version.

## Reference

A description of the ROS nodes can be found [here](Reference)

## Usage Tutorial

See a step-by-step tutorial [here](Tutorial). 

