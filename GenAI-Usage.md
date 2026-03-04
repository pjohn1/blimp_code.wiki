# GenAI Usage

The goal of this project was to learn how to assemble and program a nonlinear system. As a result, GenAI was not used for generating code that enabled this process. The primary uses for GenAI were to program a teleoperation controller (which uses my baseline controllers, GenAI just programmed the data sending from keyboard/joystick to high level controller pipeline) and testing GUI.

Other uses for GenAI were to learn how to write bytestrings over Serial, send UDP packets, create a bridge between WSL2 and OptiTrack, and other search-based queries. That being said, the code written reflects my learning from these lessons and is not artificially generated.

## Teleoperation Controller

Prompt: 

```
In the @blimp_ros/blimp_ros  package, Create a teleoperation script for both keyboard and joystick and use the logic implemented in the low and high level controllers to publish desired velocities based on user input.

For the joystick:

A - ascend
B - Descend
Forward - Fly Forward
Backward - Fly backward
Left bumper - yaw left
Right bumer - yaw right

And feel free to decide the keyboard inputs.
```

This was passed into "Plan" mode using Cursor which then used this plan to program.

## GUI

Initial Prompt:

```
I want a GUI that will enable me to setup the blimps. The first tab should allow me to iterate through IDs and assign them to the blimps. It should essentially setup the parameters outlined in the blimp_launch.py file by advertising parameters. Each class will need to have these parameters updated so will need a subscriber callback to something that will update the variables attached to these parameters.
```
This baseline prompt was then iterated to update the GUI as preferred


