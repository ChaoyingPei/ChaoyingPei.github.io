---
layout: single
title: "Research"
permalink: /research/
author_profile: true
---

Our research addresses a central question: **How can autonomous systems make effective individual and collective decisions when sensing, communication, computation, and energy are limited?**

We develop optimization and control foundations, translate them into computational algorithms, and investigate their practical relevance through aerospace and robotic applications.

## Optimization and Collective Control

Large populations of autonomous agents are difficult to coordinate using conventional agent-by-agent optimization. We investigate optimization over measures and mean-field control as mathematical frameworks for representing and optimizing collective behavior.

Our work includes:

- Optimization over probability and occupation measures
- Frank–Wolfe and related conditional-gradient algorithms
- Heterogeneous mean-field control and multi-agent coordination
- Distributed and communication-constrained autonomous systems

Applications include swarm deployment and the coordination of large-scale aerospace systems.

### Mean-Field Swarm Coordination

<figure style="display:block;width:100%;max-width:600px;margin:1rem auto 1.5rem;text-align:center;">
  <img src="/images/om-fw-pde.gif" alt="Animated comparison of occupation-measure Frank–Wolfe and PDE-based mean-field control for two-dimensional swarm navigation" width="560" style="display:block;width:100%;max-width:560px;height:auto;margin:0 auto;border:1px solid #e0e6e2;border-radius:5px;">
  <figcaption style="font-size:0.8rem;color:#52635b;margin-top:0.5rem;">Two-dimensional swarm navigation around an obstacle: occupation-measure Frank–Wolfe (OM-FW) versus a PDE-based benchmark.</figcaption>
</figure>

## Intelligent Robotics and Autonomous Systems

Autonomous robots operating in uncertain environments must determine not only where to move, but also what information to acquire and how to use their limited onboard resources.

Our research explores:

- Terrain-aware navigation and path planning
- Multimodal perception and active information acquisition
- Decision-making under sensing and computational constraints
- Hardware validation of autonomous navigation algorithms

Planetary rover navigation provides a motivating application for integrating perception, planning, and control.

### Planetary Rover Experimental Testbed

<figure style="display:block;width:100%;max-width:420px;margin:1rem auto 1.5rem;text-align:center;">
  <img src="/images/rover-testbed.png" alt="Planetary rover and Mars-analog terrain testbed" width="420" style="display:block;width:100%;max-width:420px;max-height:300px;height:auto;object-fit:contain;margin:0 auto;border-radius:5px;">
  <figcaption style="font-size:0.8rem;color:#52635b;margin-top:0.5rem;">Integrated rover platform and Mars-analog terrain testbed.</figcaption>
</figure>

Our custom-built rover platform and Mars-analog terrain testbed support research in terrain perception, sensor fusion, and autonomous navigation.

## Space Systems and Aerospace Autonomy

Space missions require reliable decisions under uncertain dynamics, limited observation opportunities, and operational constraints. We investigate optimization and data-driven modeling approaches to improve the autonomy of spacecraft and distributed space systems.

Research topics include:

- Satellite constellation coordination and observation tasking
- Atmospheric density modeling for very low Earth orbit (VLEO)
- Resource-constrained space-based Earth observation
- Spacecraft guidance and control, including entry, descent, and landing

These applications motivate new optimization and control problems while providing opportunities to evaluate fundamental methods in realistic mission settings.

### Intelligent Satellite Tasking for Maritime Surveillance

We investigate sequential allocation of limited optical imaging resources under uncertain vessel locations and intermittent observation opportunities, using certified policy improvement to support satellite tasking decisions.

<figure style="display:block;width:100%;max-width:780px;margin:1rem auto 1.5rem;text-align:center;">
  <a href="/images/dark-tanker.png"><img src="/images/dark-tanker.png" alt="Simulated optical satellite tasking comparison between Greedy, PriceGreedy and CertSwitch" width="760" style="display:block;width:100%;max-width:760px;height:auto;margin:0 auto;border-radius:5px;"></a>
  <figcaption style="font-size:0.8rem;color:#52635b;margin-top:0.5rem;">Illustrative simulated satellite imaging sequences comparing Greedy, PriceGreedy, and CertSwitch under a limited imaging budget. Click to enlarge.</figcaption>
</figure>

## Collaboration

We welcome interdisciplinary collaborations in optimization, control, robotics, and aerospace systems. For related work, see our [Publications](/publications/).

Please contact [cpk4t@mst.edu](mailto:cpk4t@mst.edu) for research inquiries.
