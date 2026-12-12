---
layout: project
title: Wind Turbine Blade Design
description: Designed, 3D-printed, and wind-tunnel tested a small three-bladed turbine rotor optimized for a real wind distribution
technologies: [XFLR5, Python, Blade Element Momentum Theory, 3D Printing, Wind Tunnel Testing]
image: /assets/images/wind-turbine/weibull_design_speed.png
imagealt: Weibull wind distribution and design wind speed
---

## Project Overview

In this team project for MAE 4272 (Fluids and Heat Transfer Laboratory), we designed, 3D-printed, and tested a set of three blades for a small wind turbine. The goal was to get as much power as possible out of a realistic wind site, described by a Weibull distribution of wind speeds, while staying within real limits: a 6 in maximum blade length, a 2000 rpm rotation limit, a 3.5 N·cm brake torque limit, and the strength of the Accura 25 resin used for printing. Because the power in the wind grows with the cube of wind speed, we identified 5.35 m/s as the wind speed that contributes the most to average power and made it our design point (figure above).

## Design Process

We compared three airfoils (NACA 4412, SD7003, and Eppler 66) in XFLR5 at the low Reynolds numbers our small blades would see, and chose the SD7003 for its high lift-to-drag ratio and consistent performance across operating conditions. Using blade element momentum theory, we wrote a Python script that set the chord and twist at 21 stations along the span so every section would sit at its best angle of attack (7°) at a design tip speed ratio of 5. Before printing, we checked the design against the test limits with a torque model and a bending-stress analysis, which showed a safety factor of about 35 against material failure.

## Testing and Results

We tested the rotor in a wind tunnel, using a hysteresis brake to load it while recording torque, rotation rate, and wind speed. Our first test protocol stalled the rotor before we could capture peak power, so we redesigned it to step the brake torque at fixed wind speeds, which produced clean power curves from 5.1 to 6.1 m/s. The rotor produced up to 2.6 W, but its best performance occurred at a tip speed ratio near 7 rather than the design value of 5, and at the design wind speed it reached about half of our 2.7 W target. We traced this to the blade sections stalling earlier than the airfoil simulations predicted at these low Reynolds numbers, a useful lesson in how far simulation data can be trusted for small rotors.

<img src="{{ 'assets/images/wind-turbine/cp_vs_tsr.png' | relative_url }}" alt="Power coefficient vs. tip speed ratio" width="100%">
*Measured power coefficient vs. tip speed ratio at each wind speed. Every curve peaks near a tip speed ratio of 7, above the design value of 5.*

## My Contribution

I proposed the SD7003 airfoil and helped justify the choice using XFLR5 lift-to-drag comparisons, helped select the 7° design angle of attack, and found the chord-length equation from blade element momentum theory that we used to size the blade. After testing, I created all of the results figures and led the performance evaluation, including the power coefficient and Weibull-weighted analyses that compared our measured performance against the design targets. I also wrote the executive summary, performance assessment approach, and conclusion of our final report.

Our full final report is below:

<iframe src="{{ 'assets/images/wind-turbine/MAE_4272_Final_Design_Report.pdf' | relative_url }}" width="100%" height="800px"></iframe>
