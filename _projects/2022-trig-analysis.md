---
layout: project
title: Ithaca Bridge Truss Design
description: Helping people over water
technologies:
  - Google
  - OneNote
featured: false   # change to true to always show this project on your home page
image: /assets/images/function-graph.png
imagealt: Waddell "A" Truss
---

> 📄 **Example page.** Replace all of it with your own project. The Latin text below is
> filler, here to show what a finished page looks like.

As part of a class project, I designed a potential truss bridge that satisfies the following requirements:
![Photo of old radio]({{ "/assets/images/2020-portfolio-fig5.png" | relative_url }}){: .inline-image-l}
![Shaded rendering of earlier version]({{ "/assets/images/2020-portfolio-fig5.png" | relative_url }}){: .inline-image-r style="width: 3000px"}
Taking inspiration from the Waddell "A" truss bridge, I took the model and expanded the horizontal dimensions to fit the span of the bridge of 12 meters. Then I proceeded to draw a free body diagram of the design; note that the 30 kN of force is spread out equally across the bridge, thus the amount of force on each joint can be found. Reaction forces are the other external forces present:
image: /assets/images/2020-portfolio-fig1.png
imagealt: Free Body Diagram of Design
Then I calculated the internal force in each member using the method of joints; positive means the member is in tension while negative means the member is in compression.
image: /assets/images/2020-portfolio-fig2.png
imagealt: Method of Joins Calculations
In order to find the maximum vertical deflection, I used the unit-load method governed by the following equation:
image: /assets/images/2020-portfolio-fig6.png
imagealt: Unit-load Method Equation
n is the unit internal force created in a member due to a 1-unit force downwards on a specific joint. N is the original internal force (which we found from the FBD).
We can calculate the different n's by exerting a 1 kN downward force on point G and use the method of joints again. The free body diagram looks like this:
image: /assets/images/2020-portfolio-fig3.png
imagealt: Unit-load Method Free Body Diagram
I then found the internal forces in each member, then solved the equation for deflection in terms of E (Young's Modulus) and A (cross-sectional area). Choosing the material of the bridge to be steel (E = 200 GPa), and given the maximum allowable vertical deflection and factor of safety, I found the minimum cross-sectional area for this condition. Then using steel's yield stress of 250 MPa, I found another expression for the minimum value of A needed so that none of the members yield given the factor of safety of 2. Choosing a cross-sectional area of 300 mm^2, I also calculated the weight of the structure, which came out to 89.9 kg, which is very reasonable for this design.
image: /assets/images/2020-portfolio-fig4.png
In summary, our design was inspired by the Waddell "A" Truss and made with structural steel with a cross-sectional area of 300 mm^2.
