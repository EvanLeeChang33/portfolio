---
title: "Lightweight Pedestrian Truss Bridge"
description: "Structural design and weight optimization of a pedestrian truss bridge."
year: 2026
technologies: [Statics, Mechanics of Materials, Structural Analysis]
image: assets/images/final-design.jpg
imagealt: Engineering drawing of a pedestrian truss bridge
featured: true
---

## Executive Summary

The objective of this project was to design a lightweight pedestrian bridge spanning 12 meters and supporting a uniformly distributed load of 30 kN. Warren and Pratt designs were initially considered, with the Warren truss design eventually winning out on the advantage with uniformly distributed loads and material cost. The method of joints was used to calculate the internal member forces, considering the applied load, reaction forces, and the member weight. These expressions were input into Google Sheets to easily calculate the necessary cross-sectional area to meet the required factor of safety.

The final design uses ASTM A709 Steel with a cross-sectional area of 45 mm^2. This design achieved a factor of safety of 2.043, which was greater than the required 2.0. A vertical deflection of 18.3 mm was calculated, which was also less than the maximum of 25 mm. The total weight of both longitudinal trusses was 26.15 kg. All of these results satisfy the design constraints. Further analysis should done with buckling to ensure the same factor of safety.

## Design Objectives and Constraints

| Parameter | Value |
| --- | --- |
| Bridge span | 12 m |
| Truss height | 2.0–3.0 m |
| Bridge width | 2.0 m |
| Maximum vertical load | 30 kN |
| Minimum factor of safety | 2.0 |
| Maximum allowable vertical deflection | 25 mm |
| Support conditions | Pin and roller |
| Structural configuration | Planar, pin-jointed truss |

Loading Conditions:

1. Bridge must support uniformly distributed pedestrian load equal to 30 kN
2. Loading must be symmetrically transferred to 2 longitudinal trusses
3. Self-weight of truss members must be included

Additional:

1. Rigid design
2. Constructed from straight members connected by idealized pin joints
3. Symmetrical about bridge centerline

## Initial Sketches and Proposed Truss Geometry

<figure style="text-align: center;">
  <img src="{{ '/assets/images/initial-designs.jpg' | relative_url }}"
       alt="Initial Warren and Pratt truss design sketches"
       style="width: 100%; height: auto;">
  <figcaption>
    <em>Figure 1. Initial sketches of the proposed Warren and Pratt truss geometries.</em>
  </figcaption>
</figure>

## Dimensioned Engineering Drawing

<figure style="text-align: center;">
  <img src="{{ '/assets/images/dimensioned-drawing.jpg' | relative_url }}"
       alt="Dimensioned engineering drawing of the truss bridge"
       style="width: 100%; height: auto;">
  <figcaption>
    <em>Figure 2. Dimensioned engineering drawing of the proposed truss bridge.</em>
  </figcaption>
</figure>

## Free-Body Diagrams

<figure style="text-align: center;">
  <img src="{{ '/assets/images/free-body-diagrams.jpg' | relative_url }}"
       alt="Free-body diagrams showing applied loads and support reactions"
       style="width: 100%; height: auto;">
  <figcaption>
    <em>Figure 3. Free-body diagrams and support reaction analysis for the proposed truss configurations.</em>
  </figcaption>
</figure>

## Member-Force Analysis

<details>
  <summary style="cursor: pointer; font-weight: bold;">
    View Complete Member-Force Calculations
  </summary>
  <iframe
    src="{{ '/assets/member-force-analysis.pdf' | relative_url }}"
    width="100%"
    height="800px"
    title="Member-Force Analysis"
    style="border: 1px solid #ddd; margin-top: 15px;">
  </iframe>
</details>

[Open Member-Force Analysis (PDF)]({{ '/assets/member-force-analysis.pdf' | relative_url }})

## Material and Cross-Section Selection

When choosing the material for the truss, I decided not to reinvent the wheel and used Google to research the most common materials for bridge trusses. According to the North Carolina Department of Transportation, steel is the most common material. Looking more into it, I found that in the US, ASTM A709 steel is among the most common materials, thus cementing my decision.

In regards to the cross-section selection, I kept messing around with the cross section on the Google Sheets I had created until I reached a factor of safety just above 2.0, which corresponded to a cross-section of 45 mm^2. Using the Google Sheets was extremely useful, as I did not have to keep re-doing the calculations for the internal force, stress, and factor of safety.

## Stress and Factor of Safety Analysis

<figure style="text-align: center;">
  <img src="{{ '/assets/images/stress-and-factor-of-safety-analysis.jpg' | relative_url }}"
       alt="Parametric spreadsheet for stress and factor of safety analysis"
       style="width: 100%; height: auto;">
  <figcaption>
    <em>Figure 4. Parametric spreadsheet incorporating material properties, member self-weight, internal forces, and factor of safety calculations.</em>
  </figcaption>
</figure>

<a href="https://docs.google.com/spreadsheets/d/1RGx_LIMOi6WaaeRRq_V9hFSvMxRh8G43XRWPS3wwqco/edit?usp=sharing" target="_blank" rel="noopener noreferrer">
  View Parametric Design Spreadsheet (Google Sheets)
</a>

## Vertical Deflection Analysis

<details>
  <summary style="cursor: pointer; font-weight: bold;">
    View Complete Vertical Deflection Calculations
  </summary>
  <iframe
    src="{{ '/assets/vertical-deflection-analysis.pdf' | relative_url }}"
    width="100%"
    height="800px"
    title="Vertical Deflection Analysis"
    style="border: 1px solid #ddd; margin-top: 15px;">
  </iframe>
</details>

[Open Vertical Deflection Analysis (PDF)]({{ '/assets/vertical-deflection-analysis.pdf' | relative_url }})

## Total Structural Mass Calculations

Examining the Google Sheets, I used the formula for mass: m = density * cross-sectional area * length for each truss member and summed them up. This gave the mass for the entire truss on one side, so I had to multiply this number by 2, resulting in a total structural mass of **26.15 kg**.

## Design Iteration Comparisons

When initially deciding what truss design to follow, I was initially between the Warren and Pratt truss designs. According to SteelConstruction.info, Warren truss designs are best for uniformly distributed loads, which is exactly what we are dealing with. Moreover, the Pratt design has a lot more members, which would have made the individual member force analysis a LOT more complicated. Thus, I chose to keep it simple with the Warren truss design.

## Final Design

<figure style="text-align: center;">
  <img src="{{ '/assets/images/final-design.jpg' | relative_url }}"
       alt="Final pedestrian truss bridge design"
       style="width: 100%; height: auto;">
  <figcaption>
    <em>Figure 5. Final pedestrian truss bridge design.</em>
  </figcaption>
</figure>

## Engineering Recommendations

In regards to engineering recommendations, I believe the calculated cross-sectional area is too small for realistic measures. With a radius of 3.78 mm, the truss would be quite small in thickness. One important factor that was intentionally not considered was buckling, which would cause failure in this thin of a truss. In reality, buckling has a large impact on the factor of safety and cross-sectional area. Another important consideration is that the weight of the actual bridge (where the pedestrians would be walking) was not taken into consideration. If the material was wood or something else negligible in weight, this would not be as important, but for a material like concrete, the cross-sectional area would definitely have to increase. Lastly, environmental concerns were not addressed with these calculations. In reality, rust, humidity, natural wear and tear, and other factors would change the factor of safety of this design with time, but these issues are out of the scope of this project.

## AI Usage Disclosure

ChatGPT was used to help format the portfolio webpage and subtitle the figures. All the calculations, FBDs, and Google Sheets for factor of safety was all drawn and calculated by humans (i.e. me).
