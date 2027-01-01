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

Essentially we're trying to build a PCB motor without a PCB. This will require cutting very thin metal sheets (2-3mils) thick into very intricate shapes to achieve the highest efficiency possible. The machines capable of achieving this are either a CNC machine with an endmill, a laser, or wire EDM. Using a CNC machine and cutting the spiral shape with an endmill results in multiple challenges. The very thin metal required must be kept fixed very precisely. Preventing the workpiece from buckling and shearing while the cutting head moves is nontrivial. One could possibly glue the metal to a sacrificial board to hold the material down, but then after cutting the shape, how do you remove the spiral without placing any stress on the shape?

Using a laser removes a lot of the machining challenges. The laser beam never physically touches the workpiece eliminating any buckling or shearing. The spot size possible with a laser allows for extremely fine detail and complex shapes. My first attempt in manufacturing the coils was with a laser. I purchased a 10watt DPSS fiber laser <a href="https://www.endurance-lasers.com/products/an-endurance-10-watt-dpss-impulse-infrared-1064-laser-attachment">Laser Head</a> and mounted it to a CNC router <a href="https://shop.stepcraft.us/shop/stepcraft-3-d-420-cnc-system-204754?category=69#attribute_values=43,50">CNC</a>.

<img class="img-fluid" src="../img/motor_project/laser_cnc_setup.jpg">

<img class="img-fluid" src="../img/motor_project/laser_computer_setup.jpg">


My first attempts at cutting the coils was successful at achieving the precision and shape required. 


<img class="img-fluid" src="../img/motor_project/first_attempt_coil.jpg">


However, I quickly realized that I needed to place traces between each trace to hold the shape precisely.


<img class="img-fluid" src="../img/motor_project/laser_cut_coil.jpg">

<img class="img-fluid" src="../img/motor_project/laser_cut_coil2.jpg">

Unfortunately this raises an important question, how do you remove the tabs after cutting? Also, to achieve consistent cutting performance, the laser head has to move very slowly about 8-10mm/min. Cutting one coil in this manner isn't a big issue. Depending on the size, a coil can be cut in about 2hrs. However, for a functional motor, multiple coils are needed. Cutting the 40 coils in a whole sheet as shown in the above image, took almost 4 days of continuous operation. Clearly, this is way to slow to scale and doesn't meet the goal of a 24hr timeline.

This leaves us with one solution, wire EDM. Initially one might ask, "why wire EDM?" It was invented to machine very hard and difficult to machine materials, titanium, inconel, hardened tool steel, etc. A industrial size machine has a footprint of a small car, and the costs easily reach six figures. Also the requirements for tabs requires threading the wire through the material. Machines capable of that are giant since they shoot a high pressure ~2,000psi jet of water to guide the wire through the workpiece.
