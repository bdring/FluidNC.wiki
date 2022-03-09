<img src="https://github.com/bdring/FluidNC/wiki/images/delta-robot-v4-pic-1.jpg" width="400">

### Overview

CNC machines work in [Cartesian coordinate systems](https://en.wikipedia.org/wiki/Cartesian_coordinate_system). It is the standard XYZ coordinate system that gcode uses. Most CNC machines have motors that directly move in the Cartesian system. Kinematics is used when you have complex machines where multiple motors need to be coordinated.


### Setup

You add a **kinematics:** group at the top level of your config file. Each type may have sub item. Below are some examples. 

#### CoreXY

```yaml
kinematics:
  corexy:
```

#### midTbot

```yaml
kinematics:
  midtbot:
```

#### Wallplotter
```yaml
kinematics:
  WallPlotter:
    left_axis: 0
    left_anchor_x: -100.000
    left_anchor_y: 100.000
    right_axis: 1
    right_anchor_x: 100.000
    right_anchor_y: 100.000
    segment_length: 10.000
```
### Special Kinematics

The types listed above are compiled by default and you can simply add them to your config file. In the future some less popular types may be added and will not be compiled by default. Those will require a #define added to the kinematics.h file. 

### Create your own type

You can create a new type by adding a new class that is derived from the KinematicSystem class. If your machine is still based on the Cartesian system, like CoreXY, you can derive from Cartesian.

Look at all the virtual functions in Kinematic.h. You will probably want to override most of them in your class. You can search the main code to see how these are called. You can also look at other examples like CoreXY to see what is done.

There is a functional [parallel delta kinematics on Grbl_ESP32](https://github.com/bdring/Grbl_Esp32/tree/main/Grbl_Esp32/Custom), that might give you a head start if you want that type of kinematics.

### Will we make a custom one for you.

The answer is probably not. It is a lot of work and requires a machine to test on. We are happy to include your code if you write a new one.