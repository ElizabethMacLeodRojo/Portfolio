---
layout: project
title: Truss Bridge Design
description: Advanced Statics Bridge Design Portfolio Project

featured: false   # change to true to always show this project on your home page
image: /assets/images/Bridge.png
imagealt: Image of FBD of Warren Truss proposed Bridge Design
---
For this project, I was assigned to develop a suitable truss design for a lightweight pedestrian bridge across a narrow gorge. The bridge must support pedestrians safely while minimizing the amount of material used in its construction. 

I was responsible for:

1. Proposing a suitable truss configuration.
2. Selecting appropriate material, cross-sectional geometry, and dimensions of each member.
3. Verifying that the structure meets the required factor of safety.
4. Minimizing the total weight of the structure while satisfying all design requirements.

The overall objective is to develop and justify an efficient engineering solution.

## Design Requirements

The Following Specs were assigned:
![Bridge design specifications]({{ '/assets/images/BridgeSpecs.png' | relative_url }})

Additional Requirements:
- Rigid
- Constructed from straight members connected by idealized pin joints
- Symmetrical about the centerline of the bridge

For this project, I neglected any deformation caused by temperature change.

## Proposed Design

I decided to use a Warren truss configuration due to its simple geometry, rigidity, and relatively few members needed. The first step I took was creating an overall FBD representing the distributed load across one side of the bridge. Since the load is applied equally between the two truss sides, I needed to divide the 30KN applied pedestrian load by two. From there, I used the Tributary Length Method to apply vertical loads at the four lower joints experiencing the pedestrian load and solved for my reaction forces Ay and Gy.

![Initial free-body diagram]({{ '/assets/images/1st%20FBD.png' | relative_url }})

In order to determine the load each member of the truss was experiencing, I used the Method of Joints. Since the truss loading and geometry are symmetric about the center axis, corresponding members on either side of the line of symmetry would experience identical axial forces. This reduced the number of calculations required.

![Method of joints calculations]({{ '/assets/images/MOJ.png' | relative_url }})

## Truss Deflection Analysis

However, this only gave me the internal axial forces acting inside the members, along with whether each member was in tension or compression. 

Therefore, I used the Unit-Load Method to analyze the vertical deflection of the truss.

![Unit-load method calculations]({{ '/assets/images/DeflectionTruss.png' | relative_url }})

I removed all real loads and applied a unit force of 1N in the direction of deflection at joint D since it lay on the axis of symmetry.
This method allows me to calculate how the deformation of each member contributes to the collective displacement at joint D, and compare it to the allowable deflection of 25 mm.

## Material and Cross Section

Before I was able to actually calculate the vertical deflection, normal stress, and the buckling resistance of the members, I needed to choose a material and cross-sectional geometry.

I used the following equations to determine the minimum cross-sectional area. 
![Bridge Equations]({{ '/assets/images/Bridge%20Equations.png' | relative_url }})
![Material properties and design equations]({{ '/assets/images/Steel.png' | relative_url }})

I used the numerical force value from the members experiencing the most load (Members BD, CE, and DF) to calculate the minimum moment of inertia required.
I selected structural steel as my material due to its high yield strength and Young's modulus; this added both strength and stiffness to the structure and allowed me to focus on minimizing the cross-sectional area.


I initially attempted to use standard I-beam cross sections; however, the minimum area required was much smaller than that of the W100x19.3 rolled steel member (SI units), the smallest one in our approved textbook. Therefore, I decided to try out different numbers to reduce the overall weight of the structure.

I calculated both the strong-axis and weak-axis moments of inertia of the I-beam. I made sure to use the weak-axis moment of inertia with my calculations so that my buckling calculation considered the worst-case scenario.

My Google spreadsheet allowed me to adjust the dimensions of the I-beam and observe how they affected the stress, deflection, buckling resistance, and total mass. 

![Initial cross-section analysis and spreadsheet]({{ '/assets/images/Sheets%20Bridge.png' | relative_url }})

The stress F.O.S. was never the limiting factor, so I focused on the buckling and how the dimensions impacted it since it was the primary design constraint. 

## Self Weight

Once I verified that my cross-section satisfied the stress, buckling, and deflection requirements, I moved on to including the self-weight of the members.

I used the density of steel, cross-sectionalarea, and length of each member to calculate the individual masses, and then to forces by multiplying by gravitational acceleration and distributing half the member's weight to the connecting joints.

Then, I updated my FBD and repeated the Method of Joints to account for self-weight and pedestrian loading.
![Self-weight calculations and updated force analysis]({{ '/assets/images/WeightedFBD.png' | relative_url }})
![Final spreadsheet including self-weight]({{ '/assets/images/SelfWeightSheets%20Bridge.png' | relative_url }})

## Final Design
The design requirements were met.
The final design consisted of two identical structural steel Warren trusses, 12 m long, 2 m tall, and separated by a bridge of 2 m. 
![Final bridge results]({{ '/assets/images/Bridge%20Results.png' | relative_url }})
