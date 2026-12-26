# Princeton Rocketry – Active Controls

## Overview
This repo follows my work in the **Princeton Rocketry Club's Active Controls subteam**, where we design, build and test systems that steer high-power model rockets in flight.

| Project | Status | Files |
|---|---|---|
| **[Zephyr roll control](zephyr-roll-control/)**: printed middle section with three servo-driven fins | Design in progress | [Folder](zephyr-roll-control/) |
| **Black powder piston parachute ejection** | Ground tested | [CAD](CAD/), [upper drawing](drawings/upper_bulkhead_drawing.pdf), [lower drawing](drawings/lower_bulkhead_drawing.pdf) |
| **Thrust vector control (TVC) motor mount** | Bench validated | [CAD](CAD/), [drawing](drawings/motor_mount_drawing.pdf) |

*CAD files are .stl, which GitHub shows as interactive 3D models. The older parts also have .3mf files.*

## Current Project: Zephyr Roll Control
[![Middle section with control fins](zephyr-roll-control/images/middle_section.png)](zephyr-roll-control/)

A 3D-printed middle section for a 4-inch Zephyr rocket, with three fins that turn to control roll. It is modeled in CAD but not yet printed or tested. [Read more](zephyr-roll-control/).

## My Role
- **Team Lead (Jun 2025 – Present), currently co-leading with Samuel Chen:**  
  - I help organize design, testing and launch planning. Our current focus is the [Zephyr roll control](zephyr-roll-control/) section, while static-fire and flight testing wait on university approval.
  - I am implementing a structured cycle of goal-setting, planning, execution, and review to grow both the team and individuals.  
  - By personalizing each member's role to their strengths and goals, I aim to maximize both productivity and individual growth.
  - Taking on the lead role means getting out of my comfort zone and becoming comfortable with PCB design, control systems, and more, which I have been doing over the summer and plan to continue to do.

- **Mechanical Team Member (Aug 2024 – May 2025):**  
  - Modeling the Thrust Vector Control motor mount in Fusion 360 using previous iterations as references, I was able to cut down its footprint by around 20% while maintaining the desired ranges of motion.
  - The parachute ejection system was designed from scratch with references to popular online rocketry creators (like BPS Space). It began as a [hand drawn design](sketches/bulkheads_sketch.jpg), which guided the CAD modeling design and prototype testing.
  - Communication with electrical and software teams was crucial to make sure deadlines were met and the TVC/parachute system integrated seamlessly.
  - Coming into the year with ZERO rocketry and CAD experience (other than 3d printing a small American flag), I had to learn quickly by throwing myself into the deep end, from the basics of what exactly was in a rocket to designing the components that made up one.

## Technical Highlights
- **CAD & Design Tools:** SolidWorks, Fusion360, KiCad, OpenRocket
- **Fabrication:** 3D printing, heat-set inserts, precision assembly  
- **Integration:** Work with electronics and software for real-time control  
- **Testing:** Black powder testing of parachute ejection system, TVC response testing

## Future Work and Goals
- Print, bench test and, once testing is approved, fly the Zephyr roll control section  
- Move from roll control to full steering with fins further forward  
- Launch with the thrust vector control (TVC) system  
- Enhance control algorithms and improve system robustness through iterative testing and new component integration  
- Implement pre-programmed flight paths for controlled maneuvers (while staying ITAR-compliant)  
- Explore scaling designs to larger rocket platforms  
- Increase subteam visibility, documentation, and recruitment of new members  
- Establish a long-term design roadmap toward autonomous recovery and self-landing capability  

## Media
**📸 Thrust Vector Control Motor Mount**

Isometric Views
[![TVC Isometric](images/tvc_1.png)](images/tvc_1.png)
[![TVC Isometric 2](images/tvc_2.png)](images/tvc_2.png)
Bottom View
[![TVC_Bottom](images/tvc_3.png)](images/tvc_3.png)
*Access the engineering drawing for the motor mount [here](drawings/motor_mount_drawing.pdf).*

**📸 Bulkheads from Parachute Ejection System**

Upper Bulkhead
[![Upper Bulkhead](images/upper_bulkhead.png)](images/upper_bulkhead.png)
Lower Bulkhead
[![Lower Bulkhead](images/lower_bulkhead.png)](images/lower_bulkhead.png)
[![Lower Bulkhead 2](images/lower_bulkhead2.png)](images/lower_bulkhead2.png)
*Access the engineering drawing for the Upper Bulkhead [here](drawings/upper_bulkhead_drawing.pdf) and the Lower Bulkhead [here](drawings/lower_bulkhead_drawing.pdf).*

**📹 Early-Stage TVC Actuation Test**

<a href="videos/tvc_actuation.mov">
  <img src="images/tvc_test_thumb.jpg" width="300">
</a>

**📹 Parachute Ejection Test Video**

<a href="videos/parachute_ejection_test.MOV">
  <img src="images/parachute_test_thumb.jpg" width="300">
</a>

**📹 Live Fire Test Video**

*to come...*
