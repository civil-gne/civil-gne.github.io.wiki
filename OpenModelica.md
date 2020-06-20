# About
OpenModelica is

An open-source modeling and simulation environment.

Object-oriented, multi-domain modeling language for complex systems.

Intended for both industrial and academic purposes

## Pre-requisite
Basics Physics

Basic Algebra

Engineering Mathematics


# OpenModelica

Why OpenModelica?
It is completely free of cost and free to use and distribute.It has excellent solvers.
It is an equation oriented environment.
It has a brilliant capability to solve Ordinary Differential Equations.

## Obtaining OpenModelica 
www.openmodelica.org 
## Obtaining Modelica Association 
www.modelica.org


## Download instruction
Software Installation - Windows
Start the software installation 
Install OpenModelica-
1.16.0 nightly build Download or from the USB Stick (takes about 20min)
1.14.0
Software Installation – Linux (requires internet connection)
Go to https://openmodelica.org/index.php/download/down load-Linux and follow the instructions.
## first program tried in OM

```c
class Assignment
  Real x(start = 5, unit = "m");
  parameter Real a(unit = "m/s2") = 1 "Acceleration";
equation
  /* Equations */
  der(x) = -a*x;
end Assignment;
```

# Why modeling and simulation?
 Increase understanding of complex systems
* Design and optimization
* Virtual prototyping
* Verification
# What is system?
* A system is an object or collection of objects whose properties we want to study
* Natural and artificial systems
* Reasons to study: curiosity, to build it
# Examples of Complex Systems

* [Activation Energy](Activation-Energy)
* Robotics
* Automotive
* Aircrafts
* Satellites
* Biomechanics
* Power plants
* Hardware-in-the-loop, real-time simulation



