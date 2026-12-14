---
layout: project
title: "Small Wind Turbine Blade Design & Wind-Tunnel Testing"
author: "Milo Rappoport"
course: "MAE 4272: Fluids and Heat Transfer Laboratory (Cornell University)"
date: 2026-12-14
---

# Small Wind Turbine Blade Design & Wind-Tunnel Testing

## Project Overview

As part of a three-person team in MAE 4272, I designed, 3D-printed, and wind-tunnel tested a three-bladed horizontal-axis wind turbine rotor using a NACA 4412 airfoil in Accura 25 SLA resin. Our goal was to maximize mean shaft power over a Weibull wind distribution (shape $k = 5$, scale $c_W = 5\text{ m/s}$) while meeting strict hardware limits: a 152.4 mm blade length, a 2,000 rpm operating cap, a 35 mN·m magnetic particle brake torque rating, and the resin's 55 MPa flexural strength.

## Design Process

We built a 40-element Blade Element Momentum (BEM) model with Prandtl tip/hub losses and an estimated low-Reynolds-number polar, then swept 140 candidate rotors across rotation rate, design tip speed ratio ($\lambda_d$), and minimum tip chord. Because wide, low-$\lambda_d$ blades exceeded the brake's torque limit, we selected a Betz-optimum rotor at 1,600 rpm and $\lambda_d = 6$ with a 10 mm minimum tip chord for reliable printing. That choice traded 8% of predicted mean power to stay safely within the brake limit, yielding a predicted mean power of 2.29 W (peak $C_P = 0.40$ at 5 m/s) and a structural safety factor of 7.8 under worst-case bending loads.

/assests/images/fig1_blade_geometry.png
*Figure 1. Blade element force diagram and final 20-station chord and pitch distribution ($\lambda_d = 6$, 10 mm minimum chord).*

/assets/images/figure2.jpeg
*Figure 2. Assumed airfoil polar and BEM design sweep showing the selected 1,600 rpm, $\lambda_d = 6$ rotor within the 28 mN·m design torque limit.*

## Testing Summary

We tested the printed rotor in a closed-loop wind tunnel on a Placid B5Z magnetic particle brake, stepping brake current monotonically at 3.19, 3.63, and 4.03 m/s (with a repeat run matching within 2.3%–5.6%) until the rotor stalled; we stopped before the 5 m/s design wind after hearing vibration above 2,000 rpm. The rotor satisfied every geometric, torque, and structural constraint, reaching a peak power of 225 mW ($C_P = 0.058$) at 4.03 m/s and stalling near $\lambda \approx 7$. A sensitivity analysis ruled out uniformly higher drag and pointed to early laminar separation at chord Reynolds numbers of $1\times 10^4$ to $3\times 10^4$—a finding backed up by the course reference rotor, which reached a similar $C_P = 0.065$ on the same rig.

/assets/images/figure3.jpeg
*Figure 3. Measured brake power curves and power coefficient ($C_P$) vs. tip speed ratio compared with the BEM prediction at 4.03 m/s.*

## My Contribution

I owned the blade-parameter table that translated our BEM optimization into the 20-station chord, twist, and thickness schedule used to loft the blades in Fusion 360. Beyond the geometry work, I collaborated evenly with my teammates on wind-tunnel testing, post-processing the LabVIEW torque and speed data, running the sensitivity study, and presenting our findings for a second design iteration.
