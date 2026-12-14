---
layout: project
title: Fluids Laboratory Wind Turbine Blade Design
description: Class project with CAD, XFOIL wind turbine blade analysis
technologies: [Fusion, XFOIL, Python]
image: /assets/images/4272bladecad.png
---
## **Project Overview**

For the final project of MAE 4272 Fluids Laboratory, we were tasked to design to design a small-scale wind turbine blades with a team of 4, with a handful of requirements, including a maximum root to tip length of 6 inches, compatibility with a standardized hub piece, design to operate at a fixed velocity less than 2000 rpm, and used in an environment with wind following a Weibull probability distribution with *k=5* and *c=5*.

## **Design Process**
Our group chose specific design inputs, such as the NACA 4412 airfoil shape, blade angle of attack of α=10°, with speed 1200rpm and tip speed ratio of 4.75 for the small blade. We inputed these design parameters into a Python script. The script, created with the help of AI, was designed to create and evaluate our blade. We used the Schmitz blade theory, which compared to the ideal Betz theory, incorporates the reaction torque the wind turbine experiences when air hits the blades, rather than air passing straight through the wind turbine area as with the ideal model.

## **Testing summary**
Testing was done in a wind tunnel with a three-bladed turbine with the blades that we designed. A torque brake was used to create power curves for different wind speeds, and we found a peak power of 0.42 W at 5m/s windspeed, with 1800rpm turbine speed. For each increasing wind speed measured, the power curve was shifted upward, and near the maximum 2000rpm speed the turbine produced a robust power output. We found that the design turbine rpm speed of 1200 was not ideal, and the blade stalled before reaching this low of a speed.
![Power curves]({{"/assets/images/4272testing.png" | relative_url}}){:style="width:500px;"}

## **My contribution**
I helped by interfacing with the Python script using PowerShell and XFOIL to create lift and drag coefficient versus angle of attack polars and the blade design. The blade design itself was a series of 21 "stations" or segments along the blade, each with its individual pitch (twist) and chord length to maintain the angle of attack across the blade.

## **Figures**
Some additional figures are the taper and twist of the blade. The taper is uniform for the first three stations to prevent blade overlap once installed on the predesigned blade hub, and the twist goes negative to maintain a constant α=10° across the blade. Also included is the power coefficient versus tip speed ratio curves of the blade from testing, which show that the design tip speed ratio of 4.75 is also not ideal, but was consistent around the 2000rpm peak from the other testing graph.

![Taper]({{"/assets/images/4272taper.png" | relative_url}}){:style="width:500px;"}
![Twist]({{"/assets/images/4272twist.png" | relative_url}}){:style="width:500px;"}
![Power coefficient vs TSR]({{"/assets/images/4272powercoeff.png" | relative_url}}){:style="width:500px;"}

## **Final Report**
[The final report is attached here: *MAE 4272 Group 21 Final Report*]({{ "/assets/MAE 4272 Blade Design Final Report – Group 21.pdf" | relative_url }})