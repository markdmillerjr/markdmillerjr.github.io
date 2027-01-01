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
<h2>Concept</h2>

Developing an entire manufacturing process for fabricating an electric motor is quite ambitious and is not a simple 6 month DIY project. It's going to take much trial and error and attempting different solutions to find the optimal methodology. Clearly, the most difficult process is the windings. So we'll start there. 

Essentially we're trying to build a PCB motor without a PCB. This will require cutting very thin metal sheets (2-3mils) thick into very intricate shapes to achieve the highest efficiency possible. The machines capable of achieving this are either a CNC machine with an endmill, a laser, or wire EDM. Using a CNC machine and cutting the spiral shape with an endmill results in multiple challenges. The very thin metal required must be kept fixed very precisely. Preventing the workpiece from buckling and shearing while the cutting head moves in nontrivial. One could possible glue the metal to a sacrificial board to hold the material down, but then after cutting the shape, how do you remove the spiral without placing any stress on the shape?

Using a laser removes a lot of the machining challenges. The laser beam never physically touches the workpiece eliminating any buckling or shearing. The spot size possible with a laser allows for extremely fine detail and complex shapes. My first attempt in manufacturing the coils was with a laser. I purchased a 10watt DPSS fiber laser and mounted it to a CNC router.

<a href="https://www.endurance-lasers.com/products/an-endurance-10-watt-dpss-impulse-infrared-1064-laser-attachment">laser head</a>

<a href="https://shop.stepcraft.us/shop/stepcraft-3-d-420-cnc-system-204754?category=69#attribute_values=43,50">CNC</a>

<img class="img-fluid" src="../img/motor_project/laser_cnc_setup.jpg">

<img class="img-fluid" src="../img/motor_project/laser_computer_setup.jpg">

