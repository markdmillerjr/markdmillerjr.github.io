---
layout: project
type: project
image: img/uav_project/Combined Aircraft-Undocked Iso.png
title: "Motor Project"
date: 2023-present
published: True
labels:
  - 3D Modeling
  - 3D Printing
  - Electric Motor Design
summary: "Building a PCB motor without a PCB "
---

<img class="img-fluid" src="../img/motor_project/exploded-motor.png">

<h3>Project Overview</h3>

Around the time I began to work on the secondary or "Reserve" aircraft for the UAV project, I began to realize that due to the complexity of the concept to fully optimize the design and ensure the greatest chance of success incorporating custom motors designed specifically for the project was necessary. After a quick search I realized that a fully custom motor is prohibitively expensive with very long lead times (2-3 months min). 

After getting discourged and considering giving up on the custom motor idea, I discovered Carl Bugeja's PCB motor videos. If you haven't seen them, I highly recommend giving them a look. They're honestly the inspiration behind this whole endeavour. I learned so much and was inspired to design and build my own. 
<a href="https://www.youtube.com/watch?v=_-YDuCqEwuw">PCB Motors</a>

Unfortunately as impressive as a PCB motor is it has a few inherent limitations. Somewhat ironically those limitations are due to using a PCB board. 

  Layer count cost doesn't scale linearly, which results in prohibitively expensive designs to compete with existing off the self designs
  Connecting those layers with microvias to offer the most flexiblity with winding designs also adds to the cost. Using through-hole vias reduces the cost, but also reduces the flexibility in optimizing the design
  Standard FR-4 insulating layers aren't inherently thermally conductive which further reduces the machines performance
  High copper weight layers are necessary to increase performance, but also further increases the cost

Therefore, the designer is left in a difficult position, either attempt to extract as much performance out of the PCB architecture as possible, without regards to cost, or compromise the performance with being conscious to the cost involved.

At this point, we need to take a step back and consider, "what is a PCB motor anyway?" In other words, how is the design different than a regular off the self motor? Well, PCB motors fall under the class of axial-flux motors. Broadly there are two main motor architectures, radial-flux and axial-flux. Radial-flux is by far the most common, and are the typical type of motor encountered. The reason is primarily driven by ease of manufacture.

<img class="img-fluid" src="../img/motor_project/pcb-layer-count-cost.png">

The UAV project is a concept whereas the endurance of the UAV is extended by docking with a quadcopter in mid-air and swapping out its depleted batteries for fresh ones. The project covers a range of disciplines including <i>aircraft design</i>, <i>mechanical design</i>, <i>electrical design</i>, <i>PCB design</i>, <i>electronics integration</i>, <i>autonomous control</i>, <i>stereo camera vision</i>, and <i>machine learning</i>. 

<a href="uav_background.html">Background and Motivation</a>

<a href="uav_concepts.html">Concept</a>

<a href="uav_sensor_test.html">Sensor Test</a>

<!-- <a href="magnets.html">Attachment Concepts</a> -->