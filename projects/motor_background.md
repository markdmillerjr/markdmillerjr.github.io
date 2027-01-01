---
layout: sub_project
type: sub_project
image:
title: ""
date: 2023
published: true
labels:
summary: ""
---

<h3>Background and Motivation</h3>

Around the time I began to work on the secondary or "Reserve" aircraft for the UAV project, I began to realize that due to the complexity of the concept to fully optimize the design and ensure the greatest chance of success incorporating custom motors designed specifically for the project was necessary. After a quick search I realized that a fully custom motor is prohibitively expensive with very long lead times (2-3 months min). 

After getting discourged and considering giving up on the custom motor idea, I discovered Carl Bugeja's PCB motor videos. If you haven't seen them, I highly recommend giving them a look. They're honestly the inspiration behind this whole endeavour. I learned so much and was inspired to design and build my own. 

<a href="https://www.youtube.com/watch?v=_-YDuCqEwuw">PCB Motors</a>

Unfortunately as impressive as a PCB motor is it has a few inherent limitations. Somewhat ironically those limitations are due to using a PCB board. 

<img class="img-fluid" src="../img/motor_project/pcb-layer-count-cost.png">

  - Layer count cost doesn't scale linearly, which results in prohibitively expensive designs to compete with existing off the self designs
  - Connecting those layers with microvias to offer the most flexiblity with winding designs also adds to the cost. Using through-hole vias reduces the cost, but also reduces the flexibility in optimizing the design
  - Standard FR-4 insulating layers aren't inherently thermally conductive which further reduces the machines performance
  - High copper weight layers are necessary to increase performance, but also further increases the cost

Therefore, the designer is left in a difficult position, either attempt to extract as much performance out of the PCB architecture as possible, without regards to cost, or compromise the performance with being conscious to the cost involved.

At this point, we need to take a step back and consider, "what is a PCB motor anyway?" In other words, how is the design different than a regular off the self motor? Well, PCB motors fall under the class of axial-flux motors. Broadly there are two main motor architectures, radial-flux and axial-flux. Radial-flux motors are by far the most common, and are the typical type of motor encountered. The reason is primarily driven by ease of manufacturing which reduces the cost. Also the low inertia of the rotor aids in rapidly changing directions and achieving high speeds.

The images below shows the differences in radial and axial-flux machines.

<img class="img-fluid" src="../img/motor_project/radial_vs_axial_cross_section.png">

<img class="img-fluid" src="../img/motor_project/radial_vs_axial_isometric_size_fixed.png">

Axial-flux motors were developed around the same time and at first glance seem to offer multiple advantages: shorter axial length to fit in compact spaces, lower weight due to a smaller form facter, higher power to weight ratio, and large flexibility in possible configurations including completely removing the stator core, axial flux motors are still seen as relatively niche. The primarily issue is manufacturing as illustrated in the image below.

<img class="img-fluid" src="../img/motor_project/radial_vs_axial_manufacturing.jpg">

With a radial configuration it's very simple to build the stator core by stamping the pattern in thin sheets of steel and then stacking these sheets together for the required axial length. Assembling the stator core in this manner allows for easily placing and housing the windings.
With a axial configuration the stator core is much tricker due to not being able to simply stack the sheets together. However, challenges with the stator core aren't the primary factor behind the manufacturing difficulties of axial-flux machines. It's the windings. The challenge is how to precisely place the windings in a housing that has a large open space? Traditionally, the solution was to wind the wire around a mold and then place into the slots. This requires filling the slots with epoxy to prevent them from moving around.

This process referred to as wire winding, is much more complex than the radial-flux proces of simply winding the wires into the slots of the stator core. A solution to this challenge was to fabricate the coils onto a PCB. Using a PCB has multiple advantages over wire winding, namely complete control of the placement and precision of each trace. Eliminating the requirement of filling with epoxy, and being able to be precisely repeatable. However, as described above the performance obtainable from using a PCB is inherently limited due to the nonlinear increase in costs as the boards become more complex.

Frankly, what is required is a method of manufacturing the coils with the precision and repeatability of a PCB, without being bound to the PCB manufacturing constraints. This is the goal of this project, to develop a manufacturing methodology to ease the fabrication of axial-flux motors.

One final note, you might be wondering why not just create a custom radial-flux motor, why care about axial-flux at all? Well, while radial-flux motors are relatively simple to manufacture in a industrial setting, building one that achieves similar performance as a DIY project is much more difficult. Trying to order a custom arc shaped magnet in 24hrs, is fanciful. However, because an axial-flux motor uses flat shaped magnets, changing the radius of the motor to fit the projects requirements is much more feasible. Also, while requiring specialized machines, cutting the magnets to fit the required radius is also possible. Finally, the cost of a standard flat shaped magnet compared to a arc shaped one is an order of magnitude different.