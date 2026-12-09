---
layout: project
title: Truss Design
description: ENGRD2020 Portfolio Project
technologies:
  - Statics
  - Truss Analysis
featured: true   # change to true to always show this project on your home page
image: /assets/images/warren-truss-initial-sketch.png
imagealt: 
---
## Project Overview

As part of my ENGRD 2020: Statics and Mechanics of Solids course, I was tasked with developing a suitable truss design to support a lightweight pedestrian bridge across a narrow gorge.

_Note: To view master document containing full calculations and design process, see Appendix._

### Design Objectives:
1. Propose a suitable truss configuration.
2. Select an appropriate material, cross-sectional geometry, and dimensions of each member.
3. Verify the structure meets the required factor of safety.
4. Minimize the total weight of the structure and ensure it satisfies all design requirements.

### Design Requirements:

| Parameter | Design Specification |
|-----------|----------------------|
| Bridge span | 12 m |
| Truss height | 2.0-3.0 m |
| Bridge width | 2.0 m |
| Maximum vertical load | 30 kN |
| Minimum factor of safety | 2.0 |
| Maximum allowable vertical deflection | 25 mm |
| Support conditions | Pin and roller |
| Structural configuration | Planar, pin-jointed truss |

Additional Requirements:
- Bridge must support a uniformly distributed pedestrian load equivalent to a 30 kN total vertical load.
- Loading must be transferred symmetrically to the two longitudinal trusses.
- Must be rigid.
- Costructred from straight mmbers connected by idealized pin joints.
- Symmetrical about the centerline of the bridge.

## Truss Geometry Design Process

For the truss configuration, I compared the maximum internal loads in two common trusses for bridges: a Warren truss and a Pratt truss.

### Truss Proposal #1: Warren Truss

![warren truss initial sketch](/portfolio/assets/images/warren-truss-initial-sketch.png)

Since the bridge is required to hold a distributed load equivalent to a 30kN total vertical load, and there are two longitudinal trusses, each truss needs to hold a distributed load equivalent to 15kN total. When distributed over the 12m span, this can be represented as a 1.25 kN/m distributed load (as seen in blue) in the overall FBD.

![overall fbd for warren truss initial](/portfolio/assets/images/warren-truss-overall-fbd.png)

| Reaction | Force (kN) |
|------------|------------|
| A<sub>x</sub> | 0 |
| A<sub>y</sub> | 7.5 |
| I<sub>y</sub> | 7.5 |

I used the method of joints to determine the internal load in each member. I represented the distributed vertical load by splitting the load on one member equally between its two pins. Due to the truss's symmetry, I was able to find the internal loads in all 15 members by solving for only 8 members.

![pins fbds for warren truss initial](/portfolio/assets/images/warren-truss-pins-fbds.png)

| Member | Axial Load (kN) | Tense |
|--------|-----------------|-------|
| AB, HI | -6.50 | Compression |
| AC, GI | 3.25 | Tension |
| BC, GH | 6.50 | Tension |
| BD, FH | -6.50 | Compression |
| CD, FG | -2.165 | Compression |
| CE, EG | 7.578 | Tension |
| DE, EF | 2.165 | Tension |
| DF | -8.66 | Compression |

For this truss configuration, the maximum internal load in tension is 7.58 kN, and the maximum load in compression is -8.66 kN.

### Truss Proposal #2: Pratt Truss

![pratt truss initial sketch](/portfolio/assets/images/pratt-truss-initial-sketch.png)

Again, I solved for the reactions at the supports and the internal loads.

![pratt truss overall fbd](/portfolio/assets/images/pratt-truss-overall-fbd.png)

| Reaction | Force (kN) |
|------------|------------|
| F<sub>x</sub> | 0 |
| F<sub>y</sub> | 7.5 |
| L<sub>y</sub> | 7.5 |

![pratt truss pins fbds](/portfolio/assets/images/pratt-truss-pins-fbds.png)

| Member | Axial Load (kN) | Tense |
|--------|-----------------|-------|
| AB, DE | -10 | Compression |
| AF, EL | -8.84 | Compression |
| FG, KL | 6.25 | Tension |
| AG, EK | 2.5 | Tension |
| AH, EJ | 5.30 | Tension |
| GH, JK | 6.25 | Tension |
| BH, DJ | -1.25 | Compression |
| BC, CD | -11.25 | Compression |
| BI, DI | 1.77 | Tension |
| HI, IJ | 10 | Tension |
| CI | 0 | - |

For this truss configuration, the maximum internal load in tension is 10 kN, and the maximum load in compression is -11.25 kN.

### Comparison

Both trusses use about the same total length of material (45 m for the Warren truss, 46.97 m for the Pratt truss). However, the Warren truss does a much better job at distributing the load, and its maximum internal load in both tension and compression is less than those of the Pratt truss. I decided to move forward with my proposed Warren truss configuration.

## Material & Cross-Sectional Area Selection

After selecting my truss configuration, I moved on to selecting my material and cross-sectional area. I chose to use a factor of safety of 3.0, since the minimum requirement is 2.0, but I have yet to factor in the self-weight of each member into the force analysis. Given that in the worst case, a member is put under a 7.58 kN tensile load and a -8.66 kN compressive load (when not considering its own weight), I compared the properties, required areas, and weight per unit length of three different materials: structural steel, an aluminum alloy, and timber. _See master doc in Appendix for how I calculated required area and weight per unit length._

| Material | &sigma;<sub>y</sub> (MPa) | E (GPa) | &rho; (kg/m<sup>3</sup>) | A (mm<sup>2</sup>) | Weight/m (kN/m) |
|----|----|----|----|----|----|
| Structural Steel | 250 | 200 | 7860 | 103.923 | 0.00801315 |
| Aluminum Alloy 6061-T6 | 240 | 70 | 2710 | 108.253 | 0.00287792 |
| Douglas Fir Timber (air dry) | 100 (T), 50(C)* | 13 | 470 | 519.6** | 0.00239572 |

*Ultimate strength, no yield strength available.

**Calculated separately in tension and compression, took the larger required area.

The structural steel and aluminum alloy have similar yield strengths and required cross-sectional areas. The tradeoff between them is that structural steel has a much higher Young's Modulus, so it will not deform as much, while the aluminum alloy is much lighter. The timber had a similar weight to the aluminum, but requires a larger area and has a much smaller Young's Modulus. I was concerned about whether or not a truss made of timber would remain within the 25 mm deflection limit, so I chose not to use it.

With my materials and areas chosen, I moved on to calculating and comparing the deflections of a truss made from structural steel, and one made from aluminum.

## Deflection Calculations & Material Comparison

### Steel Truss
To calculate deflection, I used the Unit-Load Method (aka the Method of Virtual Work). I accounted for the weight of each member by multiplying the weight per unit length by 3 m, then splitting it equally between the members two pins. This meant that for each pin, there was an additional downward force with magnitude 0.012 kN • # members connected to that pin.

First, I calculated the internal load in each member in the "real" truss.

![steel real overall fbd](/portfolio/assets/images/steel-real-overall.png)

| Reaction | Force (kN) |
|------------|------------|
| A<sub>x</sub> | 0 |
| A<sub>y</sub> | 7.68 |
| I<sub>y</sub> | 7.68 |

![steel real pins fbds](/portfolio/assets/images/steel-real-pins.png)

| Member | Axial Load (kN) | Tense |
|--------|-----------------|-------|
| AB, HI | -6.675 | Compression |
| AC, GI | 3.338 | Tension |
| BC, GH | 6.634 | Tension |
| BD, FH | -6.655 | Compression |
| CD, FG | -2.248 | Compression |
| CE, EG | 7.779 | Tension |
| DE, EF | 2.193 | Tension |
| EF | -8.875 | Compression |

Then, I calculated the internal load in each member in the "virtual" truss, with a unit load applied at the pin at which I wanted to calculate the deflection. Shown below is my work to calculate the deflection at pin B. _From this step onwards, I used [trussanalysis.com](https://www.trussanalysis.com/free?trussType=WarrenBridgeTruss&zforces=0_0_0%2C1_0_0%2C2_0_0%2C3_0_0%2C4_0_1%2C5_0_0%2C6_0_0%2C7_0_0%2C8_0_0&span=12&height=2.59807621135&nWeb=3&defaultProps=false&area=top-103.923_web-103.923_bot-103.923&eMod=top-20000_web-20000_bot-20000) to find internal loads._

![steel virtual overall fbd](/portfolio/assets/images/steel-virtual-overall.png)

| Member | Axial Load (unitless) | Member | Axial Load (unitless) |
|----|----|----|----|
| AB | -1.01 | EF | 0.1443 |
| AC | 0.5052 | EG | 0.2165 |
| BC | -0.1443 | FG | -0.1443 |
| BD | -0.433 | FH | -0.1443 |
| CD | 0.1443 | GH | 0.1443 |
| CE | 0.3608 | GI | 0.07217 |
| DE | -0.1443 | HI | -0.1443 |
| DF | -0.2887 | 

Finally, I used the formula &Delta; = &sum;n<sub>i</sub>N<sub>i</sub>L<sub>i</sub>/E<sub>i</sub>A<sub>i</sub> to calculate the deflection at B. With E = 200 GPa, A = 103.923 mm<sup>2</sup>, and L = 3 m, I calculated a deflection of 2.963 mm. I repeated this analysis for each pin, and got the following results.

| Pin | Vertical Deflection (mm) |
|----|----|
| A, I | 0 |
| B, H | 2.963 |
| C, G | 5.659 |
| D, F | 7.035 |
| E | 7.770 |

The maximum vertical deflection is 7.77 mm at pin E, which is well within the maximum allowable deflection of 25 mm. The total mass of this steel truss is 103.923 mm<sup>2</sup> • 7860 kg/m<sup>3</sup> • (1 m/1000 mm)<sup>2</sup> • 3 m • 15 = 36.76 kg.

Since the deflection is so low, I anticipated that a truss made out of aluminum would decrease the weight of the truss while remaining within the allowable deflection.

### Aluminum Truss

For the aluminum truss, I repeated the same procedure, however I only calculated the deflection at E, because it is the largest there.

![alum real overall fbd](/portfolio/assets/images/alum-real-overall.png)

| Member | N (kN) | n (unitless) |
|----|----|----|
| AB, HI | -6.56 | -0.5774 |
| AC, GI | 3.28 | 0.2887 |
| BC, GH | 6.545 | 0.5774 |
| BD, FH | -6.552 | -0.5774 |
| CD, FG | -2.195 | -0.5774 |
| CE, EG | 7.65 | 0.866 |
| DE, EF | 2.175 | 0.5774 |
| DF | -8.737 | -1.155 |

Plugging into the formula &Delta; = &sum;n<sub>i</sub>N<sub>i</sub>L<sub>i</sub>/E<sub>i</sub>A<sub>i</sub> with E = 70 GPa, A = 108.253 mm<sup>2</sup>, and L = 3 m, I calculated a vertical deflection of 20.975 mm at pin E, which is within the maximum allowable amount. The total mass of this aluminum truss is 108.253 mm<sup>2</sup> • 2710 kg/m<sup>3</sup> • (1 m/1000 mm)<sup>2</sup> • 3 m • 15 = 13.20 kg.

### Comparison

For my truss configuration, using steel and using aluminum both meet the vertical deflection requirement. While the aluminum truss does deflect significantly more (20.975 mm - 7.770 mm = 13.205 mm more), the aluminum is 3 times lighter. Based on the design goal of minimizing total weight while satisfying all design requirements, it would make the most sense to use aluminum alloy 6061-T6. However, there is one more important consideration to make, which is buckling.

## Buckling & Cross-Section Geometry

Buckling is not a material failure, so it can occur at loads much less than the yield stress, and it dictates the geometry of the cross-section of the members.

As previously found, the maximum internal compressive load for a member in a truss made of aluminum is 8.737 kN. Using the equation for critical load in buckling, P<sub>cr</sub> = &pi;<sup>2</sup>EI/L<sup>2</sup> for pinned-pinned boundary conditions, E = 70 GPa, and L = 3m, I found that in order for the truss to not buckle, I > 113,816.9805 mm<sup>4</sup>. However, given the current cross-sectional area of 108.253 mm<sup>2</sup> it is impossible to create a cross section with a moment of intertia that high, without creating impossibly thin, hollow members.

Instead, it is necessary to increase the cross-sectional area. To do this, I repeatedly defined hollow square cross-sections (which are good for buckling because they put material far from the center) of different sizes, keeping a thickness of at least 1 mm and ensuring it still met the minimum area requirement of A = 108.253 mm<sup>2</sup>, until one achieved the minimum I value (for a hollow square with outer radius a and inner radius b, I = (a<sup>4</sup> - b<sup>4</sup>)/12). While this does increase the weight of the overall truss, it does not risk decreasing the factor of safety (as area is inversely proportional stress). However, it could potentially increase the deflection, as it increases the weight and internal loads in the members.

| Outer Length (mm) | Inner Length (mm) | Area (mm<sup>2</sup>) | I (mm<sup>4</sup>)
|----|----|----|----:|
| 30 | 27 | 171 | 23,213.25 ❌|
| 40 | 37 | 231 | 57,153.25 ❌|
| 50 | 47 | 291 | 114,193.25 ✅|
| 49 | 46 | 285 | 107,278.75 ❌|
| 60 | 58 | 236 | 136,958.67 ✅|
| 57 | 55 | 224 | 117,114.67 ✅|
| 56 | 54 | 220 | 110,953.33 ❌|

The best cross-section I found, which minimizes area while meeting the area and moment of inertia requirements, was one with an outer side length of 57 mm , and an inner side length of 55 mm. With this new area, the new total mass of the truss is 224 mm<sup>2</sup> • 2710 kg/m<sup>3</sup> • (1 m/1000 mm)<sup>2</sup> • 3 m • 15 = 27.32 kg. While this is over double what it previously was, it is still better than the minimum weight of the steel truss of 36.76 kg.

Finally, I rechecked the deflection of the aluminum truss with the new cross-sectional area using the same method as before to ensure it does not exceed the limit, and I got a maximum deflection at pin E of 11.93* mm, which is actually an improvement from the smaller area!

*See last table of master document for calculation.

## Final Design

![final design](/portfolio/assets/images/final-design.jpg)

My final truss design is a Warren truss with length 12 m, height 3√3/2 m, and a total weight 27.32 kg. It is composed of 15 aluminum alloy 1061-T6 members of length 3 m, with hollow square cross sections with outer length 57 mm and inner length 55 mm. When a distributed load equivalent to 15 kN is applied, the maximum vertical deflection is 11.93 mm at pin E, the greatest stress in a member is 10.25 kN*/224 mm<sup>2</sup> • 1000 N/kN = 45.76 MPa, and the factor of safety against yielding is 240 MPa/45.76 MPa = 5.24.

*This is the greatest magnitude of internal loading of the larger area, see last table of master document.

## Appendix

[Click to view master doc](https://drive.google.com/file/d/1QvsELzoSMJkOcnOswt1yVr7yRpr-y6O-/view?usp=sharing)