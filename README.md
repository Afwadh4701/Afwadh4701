<p align="center">
<a href="https://github.com/Afwadh4701/agricultural-robot-navigation-ros">
  <picture>
    <source media="(max-width: 615px)" srcset="https://raw.githubusercontent.com/Afwadh4701/Afwadh4701/main/assets/field/mobile.jpg">
    <img src="./assets/field/desktop.jpg" alt="Afwadh Vezhapilly Basheer · Robotics and Mechatronics Engineer · Dubai, UAE. Illustration of my simulated agricultural rover. Open the navigation project." width="100%">
  </picture>
</a>
</p>

<p align="center">
<a href="https://github.com/Afwadh4701/Afwadh4701/blob/main/docs/Afwadh_Vezhapilly_Basheer_Robotics_Resume.pdf"><picture><source media="(max-width: 615px)" srcset="https://raw.githubusercontent.com/Afwadh4701/Afwadh4701/main/assets/field/resume-small.svg"><img src="./assets/field/resume.svg" alt="View résumé"></picture></a>
<a href="https://www.linkedin.com/in/afwadh/"><picture><source media="(max-width: 615px)" srcset="https://raw.githubusercontent.com/Afwadh4701/Afwadh4701/main/assets/field/network-small.svg"><img src="./assets/field/network.svg" alt="LinkedIn"></picture></a>
<a href="https://afwadh4701.github.io/"><picture><source media="(max-width: 615px)" srcset="https://raw.githubusercontent.com/Afwadh4701/Afwadh4701/main/assets/field/portfolio-small.svg"><img src="./assets/field/portfolio.svg" alt="Open my robotics portfolio"></picture></a>
</p>

I build mobile robot controllers, vision systems and embedded hardware. I completed my **MSc in Robotics at Heriot-Watt University Dubai in 2026**. The cover illustrates my dissertation project, a simulated rover crossing soft sand and wheel ruts.

[Download my résumé (PDF)](https://github.com/Afwadh4701/Afwadh4701/raw/main/docs/Afwadh_Vezhapilly_Basheer_Robotics_Resume.pdf)

## Robotics, vision and control

<a href="https://github.com/Afwadh4701/agricultural-robot-navigation-ros"><img src="./assets/field/navigation.svg" alt="Agricultural robot navigation · Mean DWA and TEB travel times across three simulated scenarios · Open the ROS project" width="100%"></a>

I compared two local planners in Gazebo. **DWA was faster on average in 23 of 24 conditions.** TEB stopped closer to the goal in all 24. I also wrote a Python supervisor that adjusts the rover’s speed and acceleration limits as it crosses rough ground.

<details>
<summary><strong>See the speed measurements and supervisor code</strong></summary>

On the diagonal rut crossing, the rover’s mean measured speed fell by **11.7%** and the trip took **9.28 seconds longer**. The planner still chose the route. Mean terrain risk fell in two supervised runs and rose slightly in the third.

![Mean odometry speed for the three baseline and supervised DWA runs](https://raw.githubusercontent.com/Afwadh4701/agricultural-robot-navigation-ros/main/analysis/figures/supervisor_odom_speed_comparison.png)

[ROS project](https://github.com/Afwadh4701/agricultural-robot-navigation-ros) · [All four plots](https://github.com/Afwadh4701/agricultural-robot-navigation-ros/blob/main/docs/RESULTS.md) · [Velocity supervisor](https://github.com/Afwadh4701/agricultural-robot-navigation-ros/blob/main/scripts/safety_velocity_supervisor.py)

</details>

<a href="https://github.com/Afwadh4701/robotic-machine-vision"><img src="./assets/field/vision.svg" alt="Machine vision for robotics · Measured and filtered cup positions · Open the MATLAB and Python project" width="100%"></a>

I tracked a red cup across a table. A Kalman filter reduced jitter by **29.8%** in the Python replay, though the estimate briefly overshot when the cup stopped.

<details>
<summary><strong>Watch the recording and compare the tracks</strong></summary>

[Original 18-second clip](https://github.com/Afwadh4701/robotic-machine-vision/blob/main/Robot.mp4) · [Python tracker](https://github.com/Afwadh4701/robotic-machine-vision/blob/main/python/track.py) · [MATLAB experiments](https://github.com/Afwadh4701/robotic-machine-vision/tree/main/matlab)

![The original measurements and the filtered track as the cup slows down](https://raw.githubusercontent.com/Afwadh4701/robotic-machine-vision/main/trajectory.png)

The video has no reference trajectory, so this test measures smoothness. In a separate [stereo reconstruction](https://github.com/Afwadh4701/robotic-machine-vision/blob/main/python/reconstruct.py), I triangulated **3,439 matches** from two calibrated views. The mean reprojection error was **0.17 pixels**.

</details>

<a href="https://github.com/Afwadh4701/webots-epuck-controllers"><img src="./assets/field/webots.svg" alt="e-puck controllers · The four controller states in a 60-second Webots recording · Open the team project" width="100%"></a>

Our e-puck followed a line, steered around obstacles and found the line again **twice in 60 seconds**. For our evolutionary controller, I worked on the fitness functions and expanded the robot’s sensory inputs.

<details>
<summary><strong>Inspect the controller states and fitness function</strong></summary>

The line controller switched from wall following back to the line at **22.048 s** and **48.320 s**. The team also tested light seeking and evolutionary control in separate Webots worlds.

![Webots controller states over one minute](https://raw.githubusercontent.com/Afwadh4701/webots-epuck-controllers/main/docs/line-states.png)

[Webots project](https://github.com/Afwadh4701/webots-epuck-controllers) · [Recording](https://github.com/Afwadh4701/webots-epuck-controllers/blob/main/data/line.csv) · [Fitness function](https://github.com/Afwadh4701/webots-epuck-controllers/blob/main/evolutionary-control/controllers/epuck_starter/fitness.py) · [Original plots](https://github.com/Afwadh4701/webots-epuck-controllers/tree/main/docs/original)

</details>

<a href="https://github.com/Afwadh4701/temperature-controlled-fan-system"><img src="./assets/field/fan.svg" alt="Temperature-controlled fan · PWM command by temperature · Open the firmware and Python dashboard" width="100%"></a>

I wired an **ATmega328P** to a DHT11 sensor, LCD and motor driver. The firmware controls fan speed automatically, and my Python dashboard lets the operator check readings and override the fan.

<details>
<summary><strong>View the working prototype and dashboard</strong></summary>

| Fan and controller | Python dashboard |
| --- | --- |
| ![Fan prototype running](https://raw.githubusercontent.com/Afwadh4701/temperature-controlled-fan-system/main/assets/hardware-running.jpg) | ![Temperature and controller readings in Tkinter](https://raw.githubusercontent.com/Afwadh4701/temperature-controlled-fan-system/main/assets/gui-analytics.png) |

With the default thresholds, the PWM command steps from zero to **100/255 at 24 °C** and reaches full output at **30 °C**.

[Video demo](https://youtu.be/PRpInFFTKfk) · [Circuit diagram](https://github.com/Afwadh4701/temperature-controlled-fan-system/blob/main/assets/circuit-schematic.png) · [Embedded C firmware](https://github.com/Afwadh4701/temperature-controlled-fan-system/blob/main/firmware/control.h)

</details>

<a href="https://github.com/Afwadh4701/matlab-image-processing"><img src="./assets/field/fourier.svg" alt="Image processing · Fourier reconstructions using two, four and ten coefficients · Open the MATLAB project" width="100%"></a>

I traced a cross with **44 boundary points** and reconstructed it in MATLAB. Two Fourier coefficients produced a near circle. Ten recovered the corners with a root mean square displacement of **0.017 pixels**.

<details>
<summary><strong>Compare the reconstructed outlines</strong></summary>

![The original cross and four reconstructions with increasing numbers of Fourier coefficients](https://raw.githubusercontent.com/Afwadh4701/matlab-image-processing/main/descriptor-comparison.png)

[Fourier code](https://github.com/Afwadh4701/matlab-image-processing/blob/main/transforms/fourier_boundary.m) · [Skeleton extraction](https://github.com/Afwadh4701/matlab-image-processing/tree/main/skeletons) · [All MATLAB experiments](https://github.com/Afwadh4701/matlab-image-processing)

</details>

## Other team projects

**Letter sorting gantry**  
I helped simulate a conveyor and Cartesian gantry in MATLAB, Simulink and Stateflow. The system reads the surname on each letter, moves it to the pickup point and sorts it onto one of four shelves. Unreadable letters go to a separate bin.

**Food recognition and calorie prediction**  
Our team classified 17 food categories with **88.27% accuracy** using EfficientNetB0. For calorie prediction, a random forest trained on nutrition data reached **R² ≈ 0.98**.

<details>
<summary><strong>Education and internships</strong></summary>

- **MSc Robotics** · Heriot-Watt University Dubai · 2025–2026
- **B.Tech Robotics and Mechatronics** · CHRIST University, Bangalore · 2020–2024 · GPA 9.35/10
- **Exchange programme** · THWS, Schweinfurt, Germany · Machine vision, industrial robotics and automation
- **Tenzotech** · Web development and data analysis intern · 2023–2024
- **Strokx Technologies** · Machine learning intern in 2023 and Python development intern in 2022

</details>
