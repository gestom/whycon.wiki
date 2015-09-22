##WhyCon Tutorial

###Tutorial overview

In order to use the WhyCon system, you need to make five steps:

1. Make your camera work in ROS.
2. Perform camera calibration.
3. Print a planar marker.
4. Check if you can detect the marker.
5. Set-up your coordinate frame.

This is a step-by-step tutorial, for a detailed reference of the supplied ROS nodes, please look at the [reference](Reference).

An example roslaunch is included with whycon, for easier use. Please tune this to your needs.

### Making USB camera to work in ROS

There are several drivers for USB cameras in ROS. 
We can recommend the [libuvc_camera](http://wiki.ros.org/libuvc_camera) package.
To make it work, visit [libuvc](https://github.com/ktossell/libuvc/) page and follow the installation instructions there. 
Then, go to [libuvc ROS Wiki](http://wiki.ros.org/libuvc_camera) and follow the instructions there.
**Note:** that the **sudo -E rosrun libuvc_camera camera_node** did not work for us. To solve the permission problem, we first run the 

	rosrun libuvc_camera camera_node

and checked which */dev/bus/usb/...*, needs the write rights. Then we did 

	sudo chmod 777 /dev/bus/usb/...

When creating the launch file (step 4.2 of the *libuvc ROS Wiki* tutorial), try to set the highest resolution possible - higher resolution means higher WhyCon precision.
 
### Camera Calibration

The camera to be used needs to be calibrated, i.e. you need to establish its parameters that will allow to calculate the marker distance from its known diameter and image dimensions. 
To do so, follow the corresponding [tutorial](http://wiki.ros.org/camera_calibration/Tutorials/MonocularCalibration) for monocular calibration under ROS, using the [camera_calibration](http://wiki.ros.org/camera_calibration) package.

WhyCon needs to receive calibrated images from the image_proc module. You can run this on the command line with:

    ROS_NAMESPACE=camera rosrun image_proc image_proc

The supplied roslaunch file already includes this line.

### Planar marker printing

This is the easiest step - if you are not in University of Lincoln, whose ICT department is quite incompetent.
In order to track the desired markers, it is necessary to use the supplied pattern. You can find it inside the `patterns` directory, where it resides in .pdf (for easy printing) and .svg (for easy editing using Inkscape or similar) format.

For this tutorial print the [circle.pdf](https://github.com/gestom/whycon/blob/master/patterns/circle.pdf) file, on a A4 sheet without scaling. 
This pattern has inner and outer diameters corresponding to default parameters for WhyCon. 
The actual marker starts within the thin outer line. While this outer white area is not for detection, it ensures that some white space will be surrounding the actual ring, which helps detection at shallow angles.
It is posible to print the marker at any scale and even the outer and inner diameters can be modified if necessary. Simply measure these after printing and pass the corresponding parameters to the system.

### Check detection and tracking  

To test the WhyCon ability to detect and track the marker, launch the WhyCon node:

	rosrun whycon whycon _targets:=1

You can see the detection results on the published image:

	rosrun image_view image_view image:=/whycon/image_out

and you can check the position estimate of the detected circle:

	rostopic echo /whycon/poses 

The aforementioned topic shows position and orientation of the circle in the camera coordinate system.
Now, you can setup an arbitrary coordinate system using other circular markers.

## Setting up an arbitrary coordinate system

The coordinates of the detected patterns, without any transformation, are computed with respect of the camera coordinate frame (X,Y,Z = width,height,depth).
In some cases this is fine and therefore the user need not to worry about setting a particular reference frame.
However, it may be necessary to define a particular point in space as the origin of a user defined frame.
In this case, WhyCon can be used to perform an initial step, which defines a coordinate system. 

**Note**: currently this is only implemented for a planar working space (e.g. ground plane for ground robots). In this case, the associated coordinate transform translates camera-centered 3D coordinates into 2D coordinates on a user-defined frame. This also increases precision greatly, so it is recommended in this cases. 
User-defined 3D frame setting will soon be added.

### 2D user-defined frame (plane)

For this step, you will need four markers. 
Place them in a plane, where you expect the other markers to move, i.e. if your robots have their markers on the top and they move on a planar ground, place the markers on some objects that have the same height as the robots rather then placing them on the ground.
The markers should be positioned in a way that define a rectangle. 
After positioning the four markers, run the *set_axis* node:

    rosrun whycon set_axis _axis:=name

 Once you have the patterns set, initiate the detection by issuing the following service call:

    rosservice call /set_axis/set

You can see the results on the image published by this node. After succesful detection, the computed transform will be saved to a file named "axis.yml" by default.

After performing this step, stop the node. The patterns used for this step can be removed, otherwise they will be later tracked (which may not be desired). 

**Important**: do not move the camera once axis are defined, the system assumes the camera is fixed in this case.

## Start tracking


