# Miniature Autonomous Blimps Wiki!

## Why MABs?

Historically, drones have been used in research settings to allow for testing algorithms that operate in 3D space. This comes with some limitations:

1. Catastrophic failures
2. Drones cannot coexist in an enclosed space with researchers
3. Expensive!

Blimps allow the same 3D maneuverability (albeit, slower) while removing the risks associated with drones. Thus, they can be used for both research and community outreach! This makes science more accessible and affordable.

## The Wiki

This wiki will give an overview of how to setup the MABs, teleoperate them, and begin implementing your own algorithms through low-level code or using the blimp API (not implemented yet).

## Structure

The sidebar pages will give an overview of setting up and running the blimps. If you browse through the filesystem, each package has a readme of the associated code that gives a high-level overview while each individual file has comments describing low-level implementation.

## Packages

There are five packages that are either useful or reference code:

**USEFUL CODE**

blimp_linux - package to use if you are on a machine that is natively running ROS2 (i.e. not using a virtual machine/WSL)

blimp_clean - package to use if you have ROS2 installed on WSL

blimp_msgs - essential package that defines all custom messages in the blimp ROS2 network

**REFERENCE CODE**

blimp_ros - old reference code based on a WSL machine, has some control barrier functions code

blimp_sim - basic RVIZ sim but doesn't use the blimp dynamics, more of a visualization program I used to visualize CBF geometry before testing

CS5756_Final_Project_(updated).ipynb - Reinforcement learning (PPO) station keeping controller, good reference for a higher fidelity simulation

## Reference

In the Box folder is my full MEng report detailing setup of the blimps and control structure as well as implementations in class projects. This is a great reference for gaining a deeper understanding of how our specific blimps work. Additionally, the Georgia Tech papers in the Box folder are a great reference for blimp dynamics and control.