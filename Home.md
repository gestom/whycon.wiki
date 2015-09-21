# WhyCon Manual

## How does it work?

The base of the localization system is an efficient circular marker (ring or roundel) detector.
The detector can identify and localize hundreds of markers above camera frame-rate.
The black-and white markers are easy to print. A single marker allows for obtaining 5DoF (3D position + 2 angles).
When localizing the markers in 3D with off-the-shelf USB cameras, the system achieves 1% relative localization error.
When constrained to planar, ground motions, the precision can improves up to ~0.1%.

For more in-depth description of the algorithm, please read the following publications:

>["A Practical Multirobot Localization System."](http://raw.githubusercontent.com/wiki/gestom/WhyCon/papers/2015_JINT_whycon.pdf) by T. Krajník, M. Nitsche et al. in Journal of Intelligent and Robotic Systems (JINT), 2014. [[bibtex](http://raw.githubusercontent.com/wiki/gestom/WhyCon/papers/2015_JINT_whycon.bib)].<br/>
>["External localization system for mobile robotics."](http://raw.githubusercontent.com/wiki/gestom/WhyCon/papers/2013_icar_whycon.pdf) by T. Krajník, M. Nitsche et al. in Proc. of the International Conference on Advanced Robotics (ICAR), 2013. [[bibtex](http://raw.githubusercontent.com/wiki/gestom/WhyCon/papers/2013_icar_whycon.bib)].<br/>
>["WhyCon: An Efficent, Marker-based Localization System."](http://raw.githubusercontent.com/wiki/gestom/WhyCon/papers/2015_irososar_whycon.pdf) by M. Nitsche, T. Krajník et al. in IROS Workshop on Open Source Aerial Robotics, 2015. [[bibtex](http://raw.githubusercontent.com/wiki/gestom/WhyCon/papers/2015_irososar_whycon.bib)].<br/>

## Technical Details

If you are interested on how this the algorithms are implemented, continue [here](Implementation). Note that several improvements were made with respect to the previously published version.

## Reference

A description of the ROS nodes can be found [here](Reference)

## Usage Tutorial

See a step-by-step tutorial [here](Tutorial). 

