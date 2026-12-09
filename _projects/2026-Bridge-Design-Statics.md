---
layout: project
title: Bridge Design
description: Statics Portfolio Project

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

The Following Specs were assigned:
![Bridge design specifications]({{ '/assets/images/BridgeSpecs.png' | relative_url }})

Additional Requirements:
- Rigid
- Constructed from straight members connected by idealized pin joints
- Symmetrical about the centerline of the bridge

For this project, I neglected any change that would be caused by temperature.

The first step I took was creating an overall FBD representing the distributed load across one side of the bridge, thus needing to divide the 30KN applied pedestrian load by 2. From there, I used the Tributary Length Method to apply vertical loads at the 4 pins experiencing the load and solved for my reaction forces Ay and Gy.

![Initial free-body diagram]({{ '/assets/images/1st%20FBD.png' | relative_url }})

In order to get an understanding of the load each member of the Truss was experiencing, I used the Method of Joints. Since the truss loading and geometry are symmetric about the center axis, the corresponding members on either side of the line of symmetry would experience identical axial forces. 

![Method of joints calculations]({{ '/assets/images/MOJ.png' | relative_url }})

However, this only gave me the internal axial forces acting inside the members, along with whether each member was in tension or compression. 

Therefore, I used the Unit-Load Method to analyze the deflection of the truss due to the load it was experiencing. 

![Unit-load method calculations]({{ '/assets/images/DeflectionTruss.png' | relative_url }})

I removed all real loads and applied a unit force (1N) at pin D since it lay on the axis of symmetry in the direction of deflection.
This method allowed me to calculate how the members collectively deformed and compare it to the allowable deflection overall of the bridge which is 25mm.

However, before I was able to actually calculate each deflection and add them together, the stress, or the buckling experienced, I needed to pick a material and geometry.

I used these equations to decide.
![Method of joints calculations]({{ '/assets/images/Bridge%20Equations.png' | relative_url }})
![Material properties and design equations]({{ '/assets/images/Steel.png' | relative_url }})

I needed for my material and geomrety to 

![Initial cross-section analysis and spreadsheet]({{ '/assets/images/Sheets%20Bridge.png' | relative_url }})

Once I verified that BLAH BLAH BLAH... I moved onto including the self-weight of the members and blah blah blah

![Self-weight calculations and updated force analysis]({{ '/assets/images/WeightedFBD.png' | relative_url }})

![Final spreadsheet including self-weight]({{ '/assets/images/SelfWeightSheets%20Bridge.png' | relative_url }})


