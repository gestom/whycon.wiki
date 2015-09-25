# Implementation Details

WhyCon is comprised of a very-efficient circle detector module, which employs a strategy similar to connected component labelling, although optimized for the particular case of a circular black ring pattern.
On top of this, there is a class handling the process of detecting multiple targets on a single image. 
Finally, from all the detected circles, a series of computations are performed which recover the 3D position of each circle.

For a thorough description, refer to the following papers:
 
>["A Practical Multirobot Localization System."](http://raw.githubusercontent.com/wiki/gestom/WhyCon/papers/2015_JINT_whycon.pdf) by T. Krajník, M. Nitsche et al. in Journal of Intelligent and Robotic Systems (JINT), 2014. [[bibtex](http://raw.githubusercontent.com/wiki/gestom/WhyCon/papers/2015_JINT_whycon.bib)].<br/>
>["External localization system for mobile robotics."](http://raw.githubusercontent.com/wiki/gestom/WhyCon/papers/2013_icar_whycon.pdf) by T. Krajník, M. Nitsche et al. in Proc. of the International Conference on Advanced Robotics (ICAR), 2013. [[bibtex](http://raw.githubusercontent.com/wiki/gestom/WhyCon/papers/2013_icar_whycon.bib)].<br/>
>["WhyCon: An Efficent, Marker-based Localization System."](http://raw.githubusercontent.com/wiki/gestom/WhyCon/papers/2015_irososar_whycon.pdf) by M. Nitsche, T. Krajník et al. in IROS Workshop on Open Source Aerial Robotics, 2015. [[bibtex](http://raw.githubusercontent.com/wiki/gestom/WhyCon/papers/2015_irososar_whycon.bib)].<br/>



