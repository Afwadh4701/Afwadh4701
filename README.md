<a href="https://afwadh4701.github.io/Afwadh4701/">
  <picture>
    <source media="(max-width: 620px)" srcset="https://raw.githubusercontent.com/Afwadh4701/Afwadh4701/main/assets/bench/arm-mobile.svg">
    <img width="100%" src="./assets/bench/arm.svg" alt="Afwadh Vezhapilly Basheer, Robotics and Mechatronics Engineer. Open the interactive robotics workbench.">
  </picture>
</a>

**[Move the robot arm](https://afwadh4701.github.io/Afwadh4701/#arm)** &nbsp; · &nbsp; [View résumé](https://github.com/Afwadh4701/Afwadh4701/blob/main/docs/Afwadh_Vezhapilly_Basheer_Robotics_Resume.pdf) &nbsp; · &nbsp; [Download PDF](https://github.com/Afwadh4701/Afwadh4701/raw/main/docs/Afwadh_Vezhapilly_Basheer_Robotics_Resume.pdf) &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/afwadh/)

I’m a robotics and mechatronics engineer in Dubai. For my **MSc in Robotics at Heriot-Watt University Dubai**, I studied how a simulated rover handles soft sand and wheel ruts. I built a controller that compares the speed the rover requests with the speed its odometry reports, then slows it down over rough ground.

## Try an experiment

[Open the workbench](https://afwadh4701.github.io/Afwadh4701/) and drag the arm’s wrist to see both joint angles change. The arm is a kinematics demo I built for this portfolio. The five experiments below come from my project code and recordings.

| Experiment | Try it in your browser | Source code |
| --- | --- | --- |
| Agricultural navigation | [Find the one crossing where TEB was quicker](https://afwadh4701.github.io/Afwadh4701/#terrain) | [ROS · Python](https://github.com/Afwadh4701/agricultural-robot-navigation-ros) |
| Machine vision | [Find where the cup and its estimate diverge](https://afwadh4701.github.io/Afwadh4701/#tracking) | [Python · MATLAB](https://github.com/Afwadh4701/robotic-machine-vision) |
| e-puck control | [Replay an obstacle encounter, one state at a time](https://afwadh4701.github.io/Afwadh4701/#controller) | [Webots · Python](https://github.com/Afwadh4701/webots-epuck-controllers) |
| Embedded systems | [Change the temperature or take over the fan](https://afwadh4701.github.io/Afwadh4701/#fan) | [AVR C · Tkinter](https://github.com/Afwadh4701/temperature-controlled-fan-system) |
| Image processing | [Turn a circle back into a cross](https://afwadh4701.github.io/Afwadh4701/#fourier) | [MATLAB](https://github.com/Afwadh4701/matlab-image-processing) |

## What the experiments showed

<details>
<summary><strong>01 · Rover</strong> &nbsp; How much time did slower driving cost?</summary>

DWA took less time on average in **23 of 24** simulated conditions. TEB stopped closer to the goal in **all 24**. The full soft-sand crossing was the one condition where TEB also finished sooner.

On a diagonal crossing of wheel ruts, my velocity supervisor reduced mean odometry speed by **11.7%**. The rover took **9.28 seconds** longer. The supervisor changes speed limits while the planner still chooses the route.

![Mean odometry speed with and without the supervisor in three Gazebo tests](https://raw.githubusercontent.com/Afwadh4701/agricultural-robot-navigation-ros/main/analysis/figures/supervisor_odom_speed_comparison.png)

[All four plots and results](https://github.com/Afwadh4701/agricultural-robot-navigation-ros/blob/main/docs/RESULTS.md) · [Velocity supervisor](https://github.com/Afwadh4701/agricultural-robot-navigation-ros/blob/main/scripts/safety_velocity_supervisor.py)

</details>

<details>
<summary><strong>02 · Camera</strong> &nbsp; Does a smoother track mean a more accurate one?</summary>

The Kalman filter reduced jitter by **29.8%** in my Python replay. At **6.133 seconds**, the measurement and estimate were **8.75 pixels** apart. Without a ground-truth trajectory, that gap alone cannot tell us which point was closer to the cup.

![Measured cup positions and Kalman estimates in the Python replay](https://raw.githubusercontent.com/Afwadh4701/robotic-machine-vision/main/trajectory.png)

[Watch the recording](https://github.com/Afwadh4701/robotic-machine-vision/blob/main/Robot.mp4) · [Tracker](https://github.com/Afwadh4701/robotic-machine-vision/blob/main/python/track.py) · [Camera calibration and stereo vision](https://github.com/Afwadh4701/robotic-machine-vision/tree/main/matlab)

</details>

<details>
<summary><strong>03 · e-puck</strong> &nbsp; When did the robot find the line again?</summary>

Our team’s rule-based controller switched from wall following back to line following at **22.048 s** and **48.320 s**. For the evolutionary controller, I designed fitness functions and expanded the sensory inputs. We collaborated on implementation, testing and presentation.

![Four control states during a 60-second Webots recording](https://raw.githubusercontent.com/Afwadh4701/webots-epuck-controllers/main/docs/line-states.png)

[Original team plots](https://github.com/Afwadh4701/webots-epuck-controllers/tree/main/docs/original) · [Fitness function](https://github.com/Afwadh4701/webots-epuck-controllers/blob/main/evolutionary-control/controllers/epuck_starter/fitness.py) · [Team contributions](https://github.com/Afwadh4701/webots-epuck-controllers/blob/main/docs/notes.md)

</details>

<details>
<summary><strong>04 · Fan</strong> &nbsp; What happens at 24 °C?</summary>

At the default threshold the controller jumps from off to **100 out of 255**. At 30 °C it commands full output. I built a Python interface to inspect the readings, change thresholds and switch between automatic and manual control.

<p><img width="62%" src="https://raw.githubusercontent.com/Afwadh4701/temperature-controlled-fan-system/main/assets/hardware-running.jpg" alt="The assembled temperature-controlled fan running on the bench"></p>

[Watch the hardware demo](https://youtu.be/PRpInFFTKfk) · [Circuit schematic](https://github.com/Afwadh4701/temperature-controlled-fan-system/blob/main/assets/circuit-schematic.png) · [Firmware](https://github.com/Afwadh4701/temperature-controlled-fan-system/blob/main/firmware/control.h)

</details>

<details>
<summary><strong>05 · Fourier descriptors</strong> &nbsp; How many coefficients recover the corners?</summary>

I traced a cross using **44 boundary points**. Two Fourier coefficients produce a near circle. Keeping ten reduces the root mean square displacement to **0.017 pixels**.

![Outline reconstructions as more Fourier coefficients are retained](https://raw.githubusercontent.com/Afwadh4701/matlab-image-processing/main/descriptor-comparison.png)

[Boundary reconstruction](https://github.com/Afwadh4701/matlab-image-processing/blob/main/transforms/fourier_boundary.m) · [Skeleton extraction](https://github.com/Afwadh4701/matlab-image-processing/tree/main/skeletons)

</details>

## Other team projects

**Letter sorting** · I helped model a three-axis gantry in Webots and sequence its movement in MATLAB and Stateflow. Our team placed letters within **1.8 mm** of their target in simulation.

**Food recognition and calorie prediction** · Our EfficientNetB0 classifier achieved **88.27% accuracy** across 17 food categories. We also trained a random forest to predict calories from nutrition data, reaching **R² ≈ 0.98**.

<details>
<summary><strong>Education and internships</strong></summary>

- **MSc Robotics** · Heriot-Watt University Dubai · 2025–2026, completed
- **B.Tech Robotics and Mechatronics** · CHRIST University, Bangalore · 2020–2024 · GPA 9.35/10
- **Exchange programme** · THWS, Schweinfurt, Germany · Machine vision, industrial robotics and automation
- **Tenzotech** · Web development and data analysis intern · 2023–2024
- **Strokx Technologies** · Machine learning intern in 2023 and Python development intern in 2022

</details>
