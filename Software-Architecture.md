This page will go through my suggestion on what architecture is to be used for any embedded system that I will be implementing. The intent is to have a architecture which can be used for both dedicated hardware (i.e. miStepper), as well as something implemented within the Robot Operating System.
The main goal of the architecture is to have it moduler such that I *should* be able to test parts in a MATLAB/SIMULINK environment, or within a standalone ROS environment.

# Embedded System Model
So as to align with the goal of having the system moduler, the model best to use is one were the top most layer is what will be interfacing with the user, and the bottom most layer will be interfacing directly with the hardware.
```
Top Layer    -> Application Layer
Middle Layer -> System Layer
Lowest Layer -> Hardware Layer / OS
```

The bottom most layer will be the most hardware specific, as this would need to be tailed for what device the system is embedded on, as well as what interfaces exist.
Whereas the top most layer, will have the higher level of abstraction from this; therefore would be working with real-world parameters (speed, distances, etc.). Can therefore be put on any device; so long as similar inputs are provided.

As I want to have some level of fault detection and annunciation; as I want to be aware of any issues that the system may experience. I want to have a seperate layer which is common/shared between the System Layer/Application Layer. Along with fault detection, it will also manage a level of logging (ROS) as well as external communication.
So the model will look more like:


